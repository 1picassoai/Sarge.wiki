# Sarge

Prompts negotiate. Sarge doesn't.

**macOS on Apple silicon. One command.** Linux is coming — the installer is in the tree and refuses to run until an organ has been built for it. Windows is not in this release; if there is demand for it, say so in [Discussions](https://github.com/1picassoai/Sarge/discussions).

A small model on your own machine judges every file your coding agent writes against your repo's rules, and refuses to let the app run while a rule is broken. Nothing leaves your machine.

## Pages

- [Install and first run](Set-up-with-LangChain): the one command, what it downloads, what it verifies, and how to wire the hook into Claude Code.
- The Claude Code hook: `hooks/README.md` in the repo — what it does on every write and every run, and what it refuses to pretend.
- The rules: the README's *The rules* section shows the language; `book/universal.sarge` and `book/node.sarge` in the repo are the shipped books, every rule with a `wrong |` line and a `right |` line.
- What is measured and what is not: the README's *How this is different*, and the [v0.3.1 release notes](https://github.com/1picassoai/Sarge/releases/tag/v0.3.1) — *What is proven* and *What is NOT proven*.

Bring what your coding agent keeps getting wrong: [Discussions](https://github.com/1picassoai/Sarge/discussions).
