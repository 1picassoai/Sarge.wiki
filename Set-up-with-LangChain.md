# Install and first run

*Until v0.3.0 this page was "Set up with LangChain". The Python harness it described is test equipment now, not the product — see the last section.*

## One command

**macOS on Apple silicon**, in a terminal, in whatever folder you want Sarge to live:

```bash
curl -fsSL https://raw.githubusercontent.com/1picassoai/Sarge/main/install.sh | bash
```

**Linux:** `install-linux.sh` is in the tree and refuses to run until an organ has been built for it. **Windows:** not in this release — say so in [Discussions](https://github.com/1picassoai/Sarge/discussions) if you want it.

**What it does, in order, and nothing else:**

1. Checks the machine: macOS on Apple silicon, Python 3.10 or newer, git, about 6 GB of disk. Warns below 8 GB of memory.
2. Clones the `v0.3.1` tag into a `Sarge` folder — the signed release. `main` is work in progress.
3. Downloads the organ — llama.cpp with the Sarge core compiled in, about 20 MB — from the v0.3.1 release, and **verifies its sha256 before unpacking it**. Then removes macOS's quarantine flag from that folder, and only that folder.
4. Builds the handshake from source with `cargo` (about three minutes), or takes it from the release if one is there.
5. Downloads the model, `Qwen3-4B-Instruct-2507-Q4_K_M.gguf`, 2.4 GB, from Hugging Face, and verifies it.
6. Writes `start-organ.sh` with **your** paths in it.
7. Starts the organ and **proves the check catches a known-bad file** before saying it is done.

A download that does not match its published hash is deleted and the install stops. Nothing is installed system-wide. Nothing leaves your machine.

## Wire it into Claude Code

1. `./start-organ.sh` — the model, on `:8421`. Leave it running.
2. `export SARGE_HOME=/path/to/Sarge` — in your shell profile, so it keeps.
3. In the repo you want guarded, put a `.sarge` at the root. Start from `book/universal.sarge`, or an empty frame:
   ```
   === sarge ===

   === end sarge ===
   ```
   Add `.sarge` to that repo's `.gitignore`.
4. Copy `hooks/settings.example.json` into that repo's `.claude/settings.json`.

That is all. From then on every file Claude Code writes is judged against your rules, and the run refuses while a rule is broken. Claude Code is the tutor here: when it gets something wrong twice, ask it to write the rule in the Sarge language, with a `wrong |` line and a `right |` line.

## What is proven and what is not (v0.3.1)

**Proven:** the hook, 8 of 8 — a bad write is a hit, the run is refused while it stands, a clean write clears it, and with `SARGE_HOME` unset or wrong it never reports a pass while checking nothing. Every published asset hashes to what the installer pins. The check passes four files of correct code and catches what it catches on the faulty ones, on the shipping binary with the shipping book.

**Not proven:** Metal has never executed — CI's Mac runners have no GPU, so no Mac speed figures exist. Nobody has compiled the tag on a Mac with Apple's own toolchain. No stranger has installed this. The check is not deterministic — it is a model judging; if a verdict surprises you, run it again and tell us. The book lists 22 rules and the check enforces 19; the README says why. Linux is not released. Intel Macs are refused, not supported.

The full list, with the reasons, is in the [release notes](https://github.com/1picassoai/Sarge/releases/tag/v0.3.1).

## What you need

| | |
|---|---|
| what you need | 8 GB RAM, 4 cores. A GPU makes it quicker; it isn't required |
| download | 2.3 GB, almost all of it the model |
| checking one file | a few seconds on a GPU, about a minute on 4 cores |
| rules it ships with | 22 for Node, 3 universal — the check enforces 19 of the 22 and 2 of the 3; the rest are guidance the model is shown but the check cannot judge on one line |
| what leaves your machine | nothing. The check only talks to a model on your own machine — it refuses any other address unless you explicitly allow it |

## When it goes wrong

| you see | do |
|---|---|
| `SARGE IS NOT CHECKING THIS FILE - ...` | the message names the one thing wrong: `SARGE_HOME` unset or pointing at the wrong folder, the handshake not built, no `.sarge` in the repo, or the organ down. Fix that thing. It never passes while checking nothing |
| `SARGE - A RULE CHECK FAILED on the file you just wrote` | the rule and the line are in the message; Claude Code fixes it and writes again |
| `SARGE - REFUSED. A rule check is still failing` | fix the file first; the run is allowed once the check passes |
| `does not match what we published, and has been deleted` | a download failed verification; run the installer again, and if it repeats, tell us |
| a hit on code you believe is right | add an `allow` line to the rule — and tell us in [Discussions](https://github.com/1picassoai/Sarge/discussions), because the cases where the check disagrees with a person are exactly what we need |

## The LangChain harness

Until v0.3.0 this page described a Python harness: a LangGraph agent around the local model, a tutor that wrote rules from its mistakes, a console page. That harness is our test equipment, not the product, and it is not what the installer sets up. Its last shipped form is the [v0.2.0 tag](https://github.com/1picassoai/Sarge/tree/v0.2.0), under `python/`.

## Doing it by hand

Building the organ yourself: `organ/README.md` in the repo.
