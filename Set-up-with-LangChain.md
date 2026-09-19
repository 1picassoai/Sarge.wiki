# Set up with LangChain, from scratch

Windows, one NVIDIA card with 8 GB. Every command below was run on 18 and 19 September 2026. The long version with the errors we hit is in the repo: `docs/GUIDE-LANGCHAIN.md` and `docs/GUIDE-STEPS.md`.

## Before you start

- NVIDIA card, 8 GB
- Rust (stable, MSVC), Python 3.10 or newer, Git
- The model file `Qwen3-4B-Instruct-2507-Q4_K_M.gguf` (the only model tested so far)
- Optional: an Anthropic key for the tutor. Without it nothing leaves your machine and no rule is ever written for you.

## 1. Clone and point at it

```bat
git clone --branch v0.1.0 https://github.com/1picassoai/Sarge.git
cd Sarge
setx SARGE_HOME %CD%
```

Open a new terminal after `setx`. `SARGE_HOME` is how the Python package and the hook find the binary, the character and the universal laws. The `--branch v0.1.0` gives you the signed release; `main` is the next version being built in public and is not signed.

## 2. Build the handshake

```bat
cd rust
cargo build --release
cd ..
```

Expect `rust\target\release\handshake.exe`. Prove it:

```bat
rust\target\release\handshake.exe --task "hello" --repo demo --rules book\universal.sarge --all
```

Expect a `## RULES FOR THIS TASK` heading and a framed block from `=== sarge ===` to `=== end sarge ===`. That block is exactly what the model is sent.

## 3. Get the organ

The organ is llama.cpp with the handshake compiled in. Two ways:

**Prebuilt (fast):** download `sarge-organ-win-x64-cuda13.zip` from the [v0.1.0 release](https://github.com/1picassoai/Sarge/releases/tag/v0.1.0) and unzip it into a folder of your choice. It holds the server with the handshake compiled in, its DLLs, `handshake.exe` and `organ.cmd`. If you do not have the CUDA 13.4 toolkit installed, unzip `cudart-win-x64-cuda13.zip` beside it. Windows x64 with CUDA 13 only; built for the RTX 4070, other cards untested.

**Build it (once, long):** follow `organ\README.md`. Clone llama.cpp at commit `89fe242` into `organ\llama-src`, apply `organ\sarge-organ.patch`, copy `organ\handshake.h` in, run `build-organ.cmd`. It ends with `organ\llama-src\build\bin\Release\llama-server.exe`.

Either way: put the model file next to it, set the model path at the top of `organ.cmd`, and start it from that folder:

```bat
organ.cmd
```

Expect, near the end of the log:

```
handshake: core compiled in - 2 INJECT rule(s), 110 tokens, ... at the root of every prompt
listening on http://127.0.0.1:8421
```

The first line is the proof. Leave this window open.

## 4. Install the Python harness

```bat
python -m venv python\.venv
python\.venv\Scripts\activate
pip install -e python
python -c "from sarge import Sarge; print('ok')"
```

Not on PyPI, by design. The clone is the install.

## 5. The tutor key (optional)

```bat
setx ANTHROPIC_API_KEY sk-ant-...
```

or put it in `%USERPROFILE%\.sarge\anthropic-key.txt`. This is the one thing that leaves your machine: on a repeated failure the tutor gets the error and the model's own file around the line; at the end of a green task it gets the files the model wrote. Never the rest of your repo.

## 6. Give your repo a rule book

In the root of the repo the agent will work on, create `.sarge`:

```
=== sarge ===

=== end sarge ===
```

Add `.sarge` to that repo's `.gitignore`. The universal laws in `book\universal.sarge` load under it on their own. The language is in `docs\SARGE-SYNTAX.md`; the tutor writes most rules for you.

## 7. Run a task

**From your own Python, three lines:**

```python
from sarge import Sarge

task = "Add GET /tools/:id returning one tool or 404. Build it, run it, and show it answering."
agent = Sarge(repo=r"C:\path\to\your\repo", task=task).agent()
result = agent.invoke({"messages": [("user", task)]})
print(result["messages"][-1].content)
```

**Inside a LangGraph agent you already have:**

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

**From the page, no code:** `console.cmd`, open `http://127.0.0.1:8420`, folder, arm HARNESS, task, Run.

## 8. Read the verdict

`WORKS` means the app started and every named endpoint answered. `BLOCKED BY A RULE` means the check stands and the run refused. `WORKS` is not `RIGHT`: read the code, then curl it yourself. The tutor's review at the end of a green task catches what the run cannot and writes it into the book for the next task.

## When it goes wrong

| you see | do |
|---|---|
| `organ not reachable at http://127.0.0.1:8421` | start `organ.cmd`, wait for "listening" |
| `SARGE IS NOT CHECKING THIS FILE - SARGE_HOME is not set` | set `SARGE_HOME`, open a new terminal |
| `handshake binary not built` | step 2 |
| `STUCK: the same failure has come back 4 times` | read the log; give a corrective task naming the fault |
| `BLOCKED BY A RULE` on code you believe is right | add an `allow` line to the rule |

Something else? Post it on [Discussions](https://github.com/1picassoai/Sarge/discussions). What you hit becomes a test case.
