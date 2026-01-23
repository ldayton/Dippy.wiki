## Threat Model

**What we protect against:** AI coding assistants making mistakes — running `rm -rf /` when they meant `rm -rf ./build`, force-pushing to main, overwriting important files.

**What we don't protect against:** Malicious actors, compromised AI, adversarial prompt injection. If someone is actively trying to bypass Dippy, they can.

## Core Philosophy

**Approve what we know is safe. Ask about everything else.**

Dippy uses a conservative allowlist approach. For each simple command, checks happen in this order:

1. **Config rules** (highest priority) — User-defined overrides
2. **Wrapper commands** — `time`, `timeout`, `command` are unwrapped; inner command analyzed
3. **Built-in allowlist** — Known safe read-only commands
4. **Version/help** — `--help`, `--version`, `-h` auto-approved on any command
5. **CLI handlers** — Tool-specific logic for git, docker, kubectl, etc.
6. **Default: ask** — Unknown commands always prompt

This means Dippy errs on the side of caution. If we don't recognize a command, we ask. There's no blocklist of "dangerous" patterns — instead, anything not explicitly safe requires approval.

## Built-in Safe Commands

Over 200 read-only commands are pre-approved:

- **File viewing:** cat, head, tail, less, bat, zcat, hexdump
- **Directory listing:** ls, tree, exa, eza, dir
- **Search:** grep, rg, ag, ack, locate, mdfind
- **Info:** stat, file, wc, du, df, pwd, readlink
- **Text processing:** cut, uniq, diff, jq, tr, paste, nl
- **System info:** ps, whoami, hostname, uname, date, uptime
- **Network diagnostics:** ping, dig, netstat, host, whois
- **Binary analysis:** nm, objdump, otool, ldd, readelf
- **Checksums:** md5sum, sha256sum, shasum, cksum
- **Conditionals:** `[`, test (after checking arguments for cmdsubs)

## CLI Handlers

Over 45 complex tools get specialized handlers that understand their subcommands:

| Tool      | Safe                      | Needs Approval              |
| --------- | ------------------------- | --------------------------- |
| git       | status, log, diff, branch | push, commit, reset, rebase |
| docker    | ps, images, inspect       | run, rm, stop, build        |
| kubectl   | get, describe, logs       | delete, apply, exec         |
| aws       | s3 ls, ec2 describe-*     | s3 rm, ec2 terminate-*      |
| terraform | plan, show, validate      | apply, destroy              |
| gh        | pr list, issue view       | pr merge, repo delete       |
| npm       | list, outdated, view      | install, publish, uninstall |
| brew      | list, info, search        | install, uninstall, upgrade |

Other handlers: 7z, ansible, auth0, awk, azure, black, cargo, cdk, curl, dmesg, env, fd, find, fzf, gcloud, helm, ifconfig, ip, isort, journalctl, openssl, packer, pip, pre-commit, prometheus, pytest, python, ruff, sed, sort, tar, tee, uv, wget, xargs, xxd, yq

## Decision Priority

Two different rules apply in different contexts:

**Config rules:** Last match wins (like gitconfig). This lets you allow broadly then deny specifics:
```
allow git *
deny git push --force *
```

**Compound commands:** Most restrictive wins when combining decisions from different parts:
```
deny > ask > allow
```

If a pipeline has one unsafe command, the whole thing requires approval.

## Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                         Raw bash string                              │
│              "cd /tmp && rm -rf * > log.txt; echo done"              │
└──────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│                           Shell Parser                               │
│                                                                      │
│  Extracts:                                                           │
│  - Simple commands (no shell syntax)                                 │
│  - Redirect targets (file paths)                                     │
│  - Pipes, compounds, subshells → broken into parts                   │
└──────────────────────────────────────────────────────────────────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    ▼                              ▼
┌─────────────────────────────┐    ┌─────────────────────────────┐
│      Simple Commands        │    │      Redirect Targets       │
│                             │    │                             │
│  1. "cd /tmp"     → allow   │    │  1. "log.txt" → ask         │
│  2. "rm -rf *"    → ask     │    │                             │
│  3. "echo done"   → allow   │    │                             │
└─────────────────────────────┘    └─────────────────────────────┘
                    │                              │
                    └──────────────┬──────────────┘
                                   ▼
                    ┌─────────────────────────────┐
                    │     Combine Decisions       │
                    │                             │
                    │  deny > ask > allow         │
                    │  Result: ASK                │
                    └─────────────────────────────┘
```

## What the Parser Handles

The parser breaks down bash syntax BEFORE rule matching:

| Syntax      | Example    | Parser Output                 |
| ----------- | ---------- | ----------------------------- |
| Semicolon   | `a; b`     | commands: `a`, `b`            |
| And         | `a && b`   | commands: `a`, `b`            |
| Or          | `a \|\| b` | commands: `a`, `b`            |
| Pipe        | `a \| b`   | commands: `a`, `b`            |
| Subshell    | `(a; b)`   | commands: `a`, `b`            |
| Command sub | `a $(b)`   | commands: `b`, `a $(...)`     |
| Redirect    | `a > f`    | commands: `a`, redirects: `f` |
| Here-doc    | `a <<EOF`  | commands: `a`                 |

**The rule engine never sees shell metacharacters.** It only sees simple command strings.

## What the Parser Does NOT Handle

- **Variable expansion:** `$HOME` stays as `$HOME` (shell expands it later)
- **Glob expansion:** `*.txt` stays as `*.txt` (shell expands it later)
- **Alias resolution:** We don't know what aliases exist

These are expanded by the shell AFTER approval. We match the literal string.

## Command Matching

After parsing, each simple command is matched against rules:

```
Command: rm -rf /tmp/build
Pattern: ask rm *
Result:  MATCH → ask for approval
```

Path normalization happens before matching:
- `./foo` → `/absolute/path/foo`
- `~/bar` → `/home/user/bar`
- `../baz` → resolved against cwd

## Redirect Matching

Redirect targets are extracted and matched separately:

```
Command: echo "data" > ~/.ssh/authorized_keys
Redirect: ~/.ssh/authorized_keys
Pattern:  ask-redirect ~/.ssh/*
Result:   MATCH → ask for approval
```

Even if the command itself is allowed, the redirect can trigger review.

**Default behavior:** Output redirects (`>`, `>>`, `2>`, etc.) with no matching redirect rule default to **ask**. This prevents accidental overwrites even without explicit rules.

## Approval Granularity

Each simple command gets its own approval decision. For:

```bash
cd /tmp && rm -rf * && echo "done"
```

The parser extracts three commands. Each is matched:
1. `cd /tmp` → check rules
2. `rm -rf *` → check rules (paths resolved relative to `/tmp`)
3. `echo "done"` → check rules

**cd tracking:** When a compound command starts with `cd <literal>`, subsequent commands have paths resolved relative to that directory. This ensures `cd /tmp && rm -rf *` correctly analyzes paths in `/tmp`, not the original cwd.

If ANY command requires approval, the whole pipeline requires approval. We can't partially execute.

## Edge Cases

### Nested Command Substitution

```bash
echo $(cat $(find . -name "*.txt"))
```

Parser extracts innermost first:
1. `find . -name "*.txt"`
2. `cat $(...)`
3. `echo $(...)`

### Redirects in Subshells

```bash
(echo foo > /tmp/a) > /tmp/b
```

Redirects: `/tmp/a`, `/tmp/b` — both checked against redirect rules.

### Here-documents

```bash
cat > /etc/passwd <<EOF
root:x:0:0::/root:/bin/bash
EOF
```

Redirect `/etc/passwd` is extracted and matched. Unquoted heredocs are also scanned for command substitutions:

```bash
cat <<EOF
$(rm -rf /)
EOF
```

This triggers approval because the cmdsub contains `rm -rf /`. Quoted heredocs (`<<'EOF'`) are not expanded by bash, so they're treated as data.

### Process Substitution

```bash
diff <(cat a) <(cat b)
```

Commands extracted: `cat a`, `cat b`, `diff <(...) <(...)`.

### Command Substitution Injection

```bash
git push $(echo origin) main
```

Even if the inner command (`echo origin`) is safe, passing a pure `$(...)` as an argument to a CLI handler that needs approval triggers an ask. This prevents injection attacks where a safe-looking cmdsub could be replaced with something dangerous.

### Arithmetic Expressions

```bash
(( x = $(dangerous_cmd) ))
```

Command substitutions inside `(( ))` arithmetic are analyzed.

### Parameter Expansions

```bash
echo ${x:-$(rm -rf /)}
```

Command substitutions nested in parameter expansions (`${x:-...}`, `${x:=...}`, etc.) are analyzed.

### C-style For Loops

```bash
for (( i=$(rm foo); i<10; i++ )); do echo $i; done
```

Command substitutions in init, condition, and increment expressions are analyzed.

## Trust Assumptions

1. **Parser correctness:** We trust our shell parser to correctly decompose bash syntax. A parser bug could let commands slip through.

2. **AI cooperation:** The AI isn't actively encoding malicious commands in ways designed to evade parsing (base64, eval tricks, etc.).

3. **Single-layer execution:** The command runs in one shell. We don't trace into scripts or binaries that are executed.

## Effective Patterns

```
# These work because parser extracts the rm command
ask rm -rf *
ask rm -rf /*

# Catches dangerous git operations
ask git push --force *
ask git reset --hard *

# Protect sensitive files
ask-redirect /etc/*
ask-redirect ~/.ssh/*
ask-redirect **/.env*
```

## What Patterns Can't Catch

```
# Can't see inside scripts
./malicious-script.sh    # Pattern "ask rm *" won't help

# Can't see after variable expansion
rm -rf $DANGEROUS_PATH   # We see literal "$DANGEROUS_PATH"

# Can't resolve aliases
ll                       # If aliased to "ls -la", we see "ll"
```

## Summary

The key insight: **rule matching operates on parsed commands, not raw bash.**

This means:
- `echo hi; rm -rf /` → two commands, each matched separately
- Patterns are simple globs, not shell-aware
- Parser handles the complexity, rule engine stays simple
- Unknown syntax → ask (fail safe)
