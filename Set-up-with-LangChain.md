# Install and first run

## One command

In PowerShell, in whatever folder you want Sarge to live:

```powershell
irm https://raw.githubusercontent.com/1picassoai/Sarge/main/install.ps1 | iex
```

**What it does, in order, and nothing else:**

1. Checks you have Python 3.10+ and about 4 GB of disk.
2. Clones the `v0.1.0` tag into `.\Sarge`.
3. Downloads the prebuilt organ (46 MB) from this repo's release.
4. Downloads the CUDA runtime (405 MB) **only** if you have an NVIDIA card and no toolkit.
5. Downloads the model, `Qwen3-4B-Instruct-2507-Q4_K_M.gguf`, 2.4 GB, from Hugging Face.
6. `pip install -e python` — the harness, into that clone.
7. Writes `start-organ.cmd` and `start-console.cmd` with **your** paths in them.
8. Starts the organ and **proves the check catches a known-bad file** before saying it is done.

Nothing is installed system-wide. Nothing leaves your machine.

Then:

```
start-organ.cmd      the model, on :8421   (leave this window running)
start-console.cmd    the page, on :8420
```

Open `http://127.0.0.1:8420`. Pick a folder, type a task, press Run.

## What you need

**8 GB RAM and 4 CPU cores.** A GPU is optional.

Measured on Qwen3-4B (Q4_K_M), same prompt on each:

| | 4 cores, no GPU | 8 cores, no GPU | 8 GB GPU |
|---|---|---|---|
| writing code | 11.6 tok/s | 13.7 tok/s | 72 tok/s |
| reading a file to judge it | 300 tok/s | 259 tok/s | 405 tok/s |

Judging is fast everywhere — about a second a file with no GPU at all. Writing is the slow
half: roughly a minute per hundred lines on a CPU, about six times quicker on a card.

## The tutor (optional)

The tutor is the one thing that leaves your machine, and only if you give it a key:

```powershell
setx ANTHROPIC_API_KEY sk-ant-...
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

Add `.sarge` to that repo's `.gitignore`. The universal laws in `book\universal.sarge` load
underneath it automatically. The language is in `docs\SARGE-SYNTAX.md`; the tutor writes most
rules for you.

## From your own LangGraph agent

Three lines:

```python
from sarge import Sarge

task = "Add GET /tools/:id returning one tool or 404. Build it, run it, and show it answering."
agent = Sarge(repo=r"C:\path\to\your\repo", task=task).agent()
result = agent.invoke({"messages": [("user", task)]})
print(result["messages"][-1].content)
```

Or take the pieces into an agent you already have:

```python
from langchain.agents import create_agent
from sarge import Sarge

s = Sarge(repo=r"C:\path\to\your\repo", task=task)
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
| `organ not reachable at http://127.0.0.1:8421` | start `start-organ.cmd`, wait for it to answer |
| `SARGE IS NOT CHECKING THIS FILE - SARGE_HOME is not set` | open a new terminal; the installer sets it |
| `STUCK: the same failure has come back 4 times` | read the log, then give a corrective task naming the fault |
| `BLOCKED BY A RULE` on code you believe is right | add an `allow` line to the rule |

Anything else, or anything the check missed: **[Discussions](https://github.com/1picassoai/Sarge/discussions)**.

## Doing it by hand

If you would rather not run a script, every command is written out in `docs/GUIDE-LANGCHAIN.md`
in the repo, with what we saw at each step.
