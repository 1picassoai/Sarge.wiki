# Install and first run

## One command

**Windows x64**, in PowerShell, in whatever folder you want Sarge to live:

```powershell
irm https://raw.githubusercontent.com/1picassoai/Sarge/main/install.ps1 | iex
```

**macOS on Apple silicon**, in a terminal:

```bash
curl -fsSL https://raw.githubusercontent.com/1picassoai/Sarge/main/install.sh | bash
```

**What it does, in order, and nothing else:**

1. Checks you have Python 3.10+ and enough disk.
2. Clones the `v0.2.0` tag into a `Sarge` folder.
3. Downloads the prebuilt organ for your platform from the release, and **verifies its sha256**.
4. Windows only: downloads the CUDA runtime (405 MB) **only** if you have an NVIDIA card and no toolkit, and verifies it.
5. Downloads the model, `Qwen3-4B-Instruct-2507-Q4_K_M.gguf`, 2.4 GB, from Hugging Face, and verifies it.
6. `pip install -e python` — the harness, into that clone.
7. Writes the two start scripts with **your** paths in them.
8. Starts the organ and **proves the check catches a known-bad file** before saying it is done.

A download that does not match its published hash is deleted and the install stops.
Nothing is installed system-wide. Nothing leaves your machine.

Then:

```
start-organ      the model, on :8421   (leave this window running)
start-console    the page, on :8420
```

`.cmd` on Windows, `.sh` on macOS. Open `http://127.0.0.1:8420`. Pick a folder, type a task, press Run.

### macOS: what is proven and what is not

macOS support is new (v0.2.0). It is built and tested on Apple silicon by CI, which has no
GPU — so the install and the check are proven there, and **Metal has never been exercised.**
No Mac speed figures are published for that reason. Intel Macs are refused, not supported.

The organ is not yet signed or notarised by Apple, so the installer runs
`xattr -dr com.apple.quarantine` on the folder it just unpacked, and only that folder.
Without it macOS shows a security dialog for every library in the organ. This is a
documented trade-off; notarisation is the real fix and it is on the list.

If it misbehaves on your machine, say so in
[Discussions](https://github.com/1picassoai/Sarge/discussions) and it gets fixed.

## What you need

**8 GB RAM and 4 CPU cores.** A GPU makes it faster; it is not required.

Measured on Qwen3-4B (Q4_K_M), the model Sarge runs with, on a quiet Windows machine with
an 8 GB NVIDIA card. No Mac figures yet:

| | 4 cores, no GPU | 8 GB GPU |
|---|---|---|
| writing code | 11.4 tok/s | 72 tok/s |
| checking one 2,250-token file | ~70 s | a few seconds |

It runs on a plain laptop, and it is comfortable on a card.

## The tutor (optional)

The tutor is the one thing that leaves your machine, and only if you give it a key:

```powershell
setx ANTHROPIC_API_KEY sk-ant-...        # Windows
```
```bash
export ANTHROPIC_API_KEY=sk-ant-...      # macOS
```

It is called rarely: when the model fails the same way twice, and once at the end of a green
task. It receives the error, the model's own file around the line, and at the end the files
the model wrote. Never the rest of your repo. **No key, nothing leaves, and no rule is ever
written for you.**

## Your repo's rule book

At the root of the repo Sarge will work on, create `.sarge`:

```
=== sarge ===

=== end sarge ===
```

Add `.sarge` to that repo's `.gitignore`. The universal laws in `book/universal.sarge` load
underneath it automatically. The language is in `docs/SARGE-SYNTAX.md`; the tutor writes most
rules for you.

## From your own LangGraph agent

Three lines:

```python
from sarge import Sarge

task = "Add GET /tools/:id returning one tool or 404. Build it, run it, and show it answering."
agent = Sarge(repo="/path/to/your/repo", task=task).agent()
result = agent.invoke({"messages": [("user", task)]})
print(result["messages"][-1].content)
```

Or take the pieces into an agent you already have:

```python
from langchain.agents import create_agent
from sarge import Sarge

s = Sarge(repo="/path/to/your/repo", task=task)
graph = create_agent(
    s.llm(),                                        # the organ, as ChatOpenAI on the local port
    s.tools(),                                      # list_files read_file edit_file write_file run_build run_app ask_tutor
    system_prompt=s.character(),
    middleware=[s.recover(), s.rules(), s.stop()],  # keep s.rules(): it puts the book at the tail of every call
)
```

Add your own tools to `s.tools()`. Keep `s.rules()` — that is the part that makes the book bind.

## Reading the verdict

`WORKS` means the app started and every named endpoint answered. `BLOCKED BY A RULE` means the
check stands and the run refused.

**`WORKS` is not `RIGHT`.** Read the code, then curl it yourself. The tutor's review at the end
of a green task catches what the run cannot, and writes it into the book for next time.

## When it goes wrong

| you see | do |
|---|---|
| `organ not reachable at http://127.0.0.1:8421` | start `start-organ` (`.cmd` / `.sh`), wait for it to answer |
| `SARGE IS NOT CHECKING THIS FILE - SARGE_HOME is not set` | Windows: open a new terminal, the installer sets it. macOS: `export SARGE_HOME=/path/to/Sarge` in your shell profile |
| `does not match what we published, and has been deleted` | a download failed verification; run the installer again, and if it repeats, tell us |
| `STUCK: the same failure has come back 4 times` | read the log, then give a corrective task naming the fault |
| `BLOCKED BY A RULE` on code you believe is right | add an `allow` line to the rule |

Anything else, or anything the check missed: **[Discussions](https://github.com/1picassoai/Sarge/discussions)**.

## Doing it by hand

If you would rather not run a script, every command is written out in `docs/GUIDE-LANGCHAIN.md`
in the repo, with what we saw at each step. Building the organ yourself: `organ/README.md`.
