# Isar Coffee Labs

Two hands-on labs about building with Claude. The example is Isar Coffee, a small coffee
startup from Munich.

| Lab | What you do | Time |
|---|---|---|
| **Lab 1 · Eval** – `01_eval/Eval.ipynb` | Build an eval: find out where an AI agent goes wrong, and prove that a change helped | ~60 min |
| **Lab 2 · Inference** – `02_inference/Inference.ipynb` | Make an AI workflow fast and cheap without losing accuracy | ~60 min |

Do Lab 1 first: Lab 2 uses its idea of an eval to check that every speed-up keeps the answers right.

## Setup (once, about 5 minutes)

**1. Get an Anthropic API key**

- Sign up at [console.anthropic.com](https://console.anthropic.com).
- Under **Billing**, add a few dollars of credit. Both labs together cost about $1–2.
- Under **API Keys**, create a key and keep the tab open.

A Claude.ai subscription (Pro, Max) is not an API key.
If your company gave you a key for its AI gateway instead, use that. The setup then also asks
for the gateway address.

**2. Get the code**

Clone the repo with `git clone https://github.com/freund-jo/isar-coffee-labs.git`, or download it
as a zip (green **Code** button on GitHub → **Download ZIP**) and unzip it. Put it in a normal local folder such as
`C:\dev\` or `~/projects/` – **not in OneDrive, Dropbox or iCloud**, because syncing breaks the setup.

**3. Run the setup**

Open the folder in VS Code (**File → Open Folder**), then **Terminal → New Terminal** and run:

```
python3 setup_labs.py        (Mac)
py setup_labs.py             (Windows)
```

Paste your key when it asks. When it says **All set**, you're done.

**4. Open the lab**

Open `01_eval/Eval.ipynb`. At the top right, click **Select Kernel** and pick **Isar Coffee Labs (.venv)**.
Run the first cell. A green **Connected** box means you're ready.

You need Python 3.10 or newer and VS Code with the *Python* and *Jupyter* extensions.

## Stuck? Ask Claude

If you use [Claude Code](https://claude.com/claude-code), open a terminal in this folder and run `claude`.

- **Setup:** say "help me set up the labs". It knows the steps and opens the setup for you.
- **The labs:** it acts as a tutor. It asks one or two questions first, then gives you the solution
  and explains why. If you want the solution straight away, just ask for it.

Other assistants such as GitHub Copilot read the same instructions from `AGENTS.md`.

Using Claude.ai instead? Upload the notebook and start with: *"Be my tutor for this lab. Ask me one
or two questions first, then give me the solution and explain why. If I ask for the solution, give it
right away."*

## Solutions

Each lab has a solved version next to it: `01_eval/Eval_solution.ipynb` and
`02_inference/Inference_solution.ipynb`. Try first – you learn more by getting stuck for a few
minutes. If you're completely lost, look at the matching cell in the solution, then go back to
your own notebook and try again.

## What's in this repo

| File | What it is |
|---|---|
| `01_eval/Eval.ipynb` | Lab 1 – the notebook you work in |
| `01_eval/Eval_solution.ipynb` | Lab 1, solved |
| `02_inference/Inference.ipynb` | Lab 2 – the notebook you work in |
| `02_inference/Inference_solution.ipynb` | Lab 2, solved |
| `02_inference/handbook.md` | The returns handbook the AI decides claims with in Lab 2 |
| `02_inference/v0_baseline.json` | A recorded run of the slow Lab 2 version, so you don't have to pay for it |
| `setup_labs.py` | The one-time setup (step 3 above) |
| `labs_common.py` | Connects the notebooks to Claude. You don't need to open it |
| `AGENTS.md` | Instructions for AI assistants, so they can help with the setup and act as your tutor |
| `CLAUDE.md` | Points Claude Code to `AGENTS.md` |

The setup also creates `.venv` (the Python environment) and `.env` (your key). Both stay on your
computer – never share or upload `.env`.

## If something goes wrong

| Problem | Fix |
|---|---|
| Red box: **Setup not done yet** | Run step 3, then pick the kernel (step 4) |
| Red box: **certificate** or **network** | Run `python3 setup_labs.py --check-tls` (Windows: `py setup_labs.py --check-tls`) |
| Red box: **key rejected** | Run step 3 again. It asks for a new key |
| Kernel not in the list | Restart VS Code once |
| `python3` not found on Windows | Use `py` |
| Accidentally broke the notebook | Copy your ✏️ cells somewhere, then get a fresh `Eval.ipynb` from the repo (`git checkout 01_eval/Eval.ipynb`, or download it again) |
