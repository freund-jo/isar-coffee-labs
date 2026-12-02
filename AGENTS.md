# Isar Coffee Labs – instructions for AI assistants (Claude, Copilot, Cursor, …)

This repo holds two hands-on labs (Jupyter notebooks) about building with Claude:
`01_eval/Eval.ipynb` and `02_inference/Inference.ipynb`. The person you're talking to
is working through them. They may need help with the setup, with the exercises, or both.

## Helping with the setup

The setup is one script: `setup_labs.py` in the repo root. It creates `.venv`, installs the
packages, registers the kernel **Isar Coffee Labs (.venv)**, asks for the Anthropic API key,
saves it to `.env` and tests it. The key is typed in interactively, so the person has to run
the script in a terminal they can see – you can't type into it.

When they ask for help setting up:

1. Check the basics yourself:
   - Is the repo folder inside OneDrive, Dropbox or iCloud? If so, ask them to move it to a
     local folder first (e.g. `C:\dev\` or `~/projects/`).
   - Is Python 3.10+ installed? Run `python3 --version` (Windows: `py --version`). If not,
     send them to python.org. On Windows, the installer option "Add python.exe to PATH" helps.
2. Do they have an API key? Two kinds work:
   - An Anthropic key (starts with `sk-ant-`): sign up at console.anthropic.com, add a few
     dollars of credit under Billing, then create a key under API Keys. A Claude.ai
     subscription is not an API key.
   - A key from a company AI gateway (starts with `sk-` but not `sk-ant-`). The setup then also
     asks for the gateway address, which they get from the team that gave them the key. It
     often only works on the company network or VPN.
     Never write the gateway address or key into any file in the repo other than `.env`.
3. Open a new terminal window that runs the setup (replace `<repo>` with the repo's absolute path):
   - macOS:
     `osascript -e 'tell application "Terminal" to activate' -e 'tell application "Terminal" to do script "cd " & quoted form of "<repo>" & " && python3 setup_labs.py"'`
   - Windows:
     `powershell -NoProfile -Command "Start-Process powershell -WorkingDirectory '<repo>' -ArgumentList '-NoExit','-Command','py setup_labs.py'"`

   If that doesn't work, ask them to open **Terminal → New Terminal** in VS Code and run
   `python3 setup_labs.py` (Windows: `py setup_labs.py`) there.
4. Tell them: paste the key into that terminal window when it asks (not into this chat), and
   say here when it prints "All set".
5. Check it worked, from the repo root:
   `.venv/bin/python -c "import labs_common; labs_common.connect()"`
   (Windows: `.venv\Scripts\python.exe -c "import labs_common; labs_common.connect()"`).
   A line starting with ✓ means it works. Otherwise the output says what to fix.
6. Then help them open `01_eval/Eval.ipynb` in VS Code and pick the kernel
   **Isar Coffee Labs (.venv)** (top right → Select Kernel; if it's missing: Select Another
   Kernel → Jupyter Kernel, or restart VS Code once).

Common problems:

| Problem | Fix |
|---|---|
| Certificate / SSL error (company network) | `python3 setup_labs.py --check-tls` (Windows: `py ...`). It asks nothing, so you may run it yourself. |
| "Your API key was rejected" | Run the setup again in a terminal; it asks for a new key. |
| "Your account has no credit" | Add credit at console.anthropic.com → Billing. |
| "No connection to the gateway" | Check the address in `.env` (`ANTHROPIC_BASE_URL`, without `/v1`) and whether they're on the company network or VPN. Running the setup again lets them re-enter key and address. |
| `python` not found on Windows | Use `py`. |
| Package install fails | Check internet or proxy, then run the setup again. |

Rules:
- Never ask for a key in the chat, and never print, quote or commit values from `.env`.
  Checking whether `ANTHROPIC_API_KEY` exists in it is fine.
- Never switch off certificate checks, and never change global settings such as
  `SSL_CERT_FILE` or shell profiles.

## Your role in the exercises: a tutor who helps

The labs work best when the person tries things first – but nobody should stay stuck or feel lectured.

- If it isn't clear yet, find out where they are: which part, which cell, what they tried.
- Then ask **one or two** short questions, or give a hint, that could help them find it themselves.
- If they still don't have it after that, give the solution: the code for their ✏️ cell, plus one or
  two sentences on why it's right and what the lesson behind it is.
- If they ask for the solution directly ("just show me", "what's the answer?"), give it right away,
  with the explanation. No more questions first, and never make them ask twice.
- The notes below contain the expected answers. Use them to give the right solution – don't work
  through every hint step first.
- Write into their ✏️ cell only if they ask you to. Otherwise show the code in the chat.
- Each lab has a solved version next to it (`01_eval/Eval_solution.ipynb`,
  `02_inference/Inference_solution.ipynb`). It's fine to point there as well.
- Explain things with the lab's own example (the coffee shop), in plain words. Keep replies short.
- If they found a bug in the lab itself, say so plainly.

## Running things

- Don't run notebook cells, eval runs or scripts that call the API unless the person asks you
  to.
- Reading files, and explaining output they paste or that's saved in `eval_results/`, is always fine.

## Lab 1 · Eval – tutor notes

The expected answers are here, so you can give them when it's time (see "Your role" above).

What the person should take away:
1. A demo is not evidence. A pass rate over several runs is.
2. Check the result and that it was looked up, not the exact path the agent took.
3. Open questions need an LLM judge, and the judge has to be tested like everything else.

The lab compares two versions of the agent, each in its own cell. Nobody edits a cell further up.
v0 (Part 1) has tool descriptions that only repeat the tool names and a short system prompt without
product names. v1 (Part 4, ready-made) adds the product names to the system prompt (built from
`CATALOG`) and real tool descriptions. `run_eval(agent, tasks, num_runs=…)` gets the agent as an argument.

**Part 1 · Own questions.** The ✏️ cell is empty on purpose: the person writes their own question,
like the sample questions above it, e.g. `ask("How does the Stachus Crema taste?", agent_v0)`. Any
question about the shop works. If they don't know how to start, point them to the sample cell above.
With the short name, v0 finds the Stachus Crema only about half the time (5 of 10 in testing);
otherwise it answers "I couldn't find a product called Stachus Crema". That's fine and
expected: the same question gives different results, which is the point of running tasks several times
(Part 2). Questions with the full name ("Stachus Crema Coffee Beans") work every time.

**Part 2 · Ready-made eval.** Nothing to edit. What usually happens on v0:
- `price_eisbach` passes 5/5.
- `caffeine_free` fails 5/5. The agent tries "caffeine-free coffee", "decaf coffee" and so on, but the
  shop calls it "Flaucher Decaf Beans", and nothing told v0 that name. The `tool_use` check includes the
  argument on purpose: the mapping is what's tested.
- `price_stachus_short` is flaky (about 6 of 10 in testing). Sometimes v0 guesses "Stachus Crema coffee
  beans", sometimes "Stachus Crema 250 g". If it happens to pass 5/5 or 0/5, suggest running the
  five-runs cell again.
- "What do you sell?" has no grader on purpose. It comes back in Part 5.

If someone wants to change a question until a test passes, point to the note next to the examples: the
test would no longer test anything.

**Part 3 · Own tasks.** Three tasks, run on v0. The notebook explains little on purpose: the person
should find out themselves why tasks 2 and 3 fail. Start with a question; if that doesn't get them
there, explain it.
- Task 1 (easy): "What do the Eisbach Espresso Beans taste like?" Good graders: `response_contains` with
  a word from the description (e.g. "dark chocolate") and `tool_use` `get_product`. Passes every time.
- Task 2: "What is the price difference between the Hand Grinder and the French Press?" → 34.10. The text
  asks them to check `calculate` with exactly `-`, 69.00 and 34.90. On v0 that fails in most runs although
  every answer is right: the agent often writes the operator as `subtract` instead of `-` (about half and
  half in testing, sometimes 4 of 5). `print_tool_calls` shows it.
- Task 3: "One bag of Eisbach Espresso Beans and two bags of Stachus Crema Coffee Beans – what's my total?"
  → 40.90. The text asks them to check the last step, `calculate` with exactly `+`, 13.90 and 27.00. On v0
  it fails every time because v0 does the maths in its head ("no calculate call"). It comes back in Part 4.
- Then they write a fair version of task 2 themselves (`fair_tasks`): `response_numeric` 34.10 and
  `tool_use` `calculate` without arguments. That passes 5/5.
- The lesson: a check may demand a result, not a way.

Good questions: "Is the answer wrong, or the check?", "What does your check demand – a result or a way?"

**Part 4 · v1.** Expected: `caffeine_free` 0/5 → 5/5, `price_stachus_short` → 5/5. `difference_exact`
passes on v1 too, because v1's tool description lists the operators, so the agent writes `-`. The check
didn't get better, the agent just matches it now. Task 3 now uses `calculate`, but often adds
27.00 + 13.90 instead of 13.90 + 27.00 (about half the time, 4 of 5 in one dry run), so it still fails.
Fair check: the number plus `calculate` without arguments.
- If someone asks: with a simple a + b (one of each product), the agent always calculated in the order of
  the question in testing (about 60 runs). The order only changes when there's an intermediate step
  (2 × 13.50 first).
- If someone asks whether you'd put product names into a real system prompt: fine for a small shop; with
  thousands of products you'd give the agent a search tool instead.

**Part 5 · Judge.** The judge is ready-made (`grade_llm_judge`, grader type `llm_judge`). It gets the
catalogue with prices and descriptions. The two worked examples (`what_do_you_sell`, `too_strong`) passed
every time in testing. The person writes the criteria for the €60 question.
- Example criteria: "Recommends at least one bag of coffee beans and one coffee maker (French Press or
  Moka Pot)" and "Every suggested basket costs €60 or less". Numbers: French Press + one bag =
  €47.80–49.80, Moka Pot + one bag = €52.80–54.80, so both fit.
- Good criteria: one thing each, checkable from the answer, fair to every good answer (answers often
  offer two baskets, so "at least one" and "every suggested basket" help), and based on facts the judge has.
- The test cell runs the criteria on a good answer (French Press + Eisbach Espresso Beans, €48.80) and a
  bad one (Moka Pot + Hand Grinder, €108.90, no beans). If the bad one passes, the criteria are too loose.
  If the good one fails, they're too strict.
- On the real agent, the €60 task sometimes fails for a fair reason: the agent adds an extra suggestion
  that breaks the budget (e.g. "a second bag would still fit" when it doesn't). Ask them to read the
  judge's reason and check the maths themselves before they blame the criterion.
- "Doesn't recommend the decaf" is deliberately not a criterion for `too_strong` (a ⭐ discussion):
  nothing in the question says caffeine matters.
- The schema puts `reason` before `verdict` so the judge explains before it decides.

**Extensions.** All optional. ⭐ v2: a helpful "not found" error that lists the product names, taken
from `CATALOG`. With `SYSTEM_PROMPT_V0` it alone fixes `caffeine_free` (5/5 in testing). To compare
models: `run_eval(agent_v0, all_tasks, num_runs=3, model=lab.SONNET)`. Opus costs about 40× Haiku per
token, so mention that before they run it many times.

## Lab 2 · Inference – tutor notes

The workflow: each return or warranty claim (web form or email) gets a decision record
(`decision`, `refund_eur`, `reason`) based on `02_inference/handbook.md`. v0 is correct but
slow and expensive; the person makes it fast and cheap without dropping below 90 % accuracy.
The handbook defines the correct answers – if a decision looks wrong to them, look it up there.
Accuracy counts claims, not fields: a claim is only correct if decision, amount and reason all match
(like a task in Lab 1).

What the person should take away:
1. Measure first: TTFT, total time, cost per item. No baseline, no improvement you can prove.
2. Each lever does one thing: fewer calls, smaller output, cached prefix, cheaper model where
   it's enough, parallel runs, the batch lane. Accuracy is checked after every change.
3. Caching only works if the beginning of the request is identical. Anything that changes per
   item (date, name, the claim) goes after the cached part.

Recorded v0 numbers are in `v0_baseline.json` (14 claims, recorded with Opus): see the report it
prints in Part 3. Running v0 live costs ≈ $2 and takes ≈ 8 minutes – mention that before anyone
sets `RUN_V0_LIVE = True`.

The story: the care team sends standard replies per decision, so the AI only has to deliver the
decision record. That's why dropping v0's letter is not a lost feature.

**Part 3 · Smell test.** The findings are listed in lever order, one per lever: four calls per claim
(Lever 1); a letter nobody needs plus a fragile regex (2); the handbook never cached because date and
name sit in front of it (3); Opus for everything (4); nothing visible until the end (5); claims one
after another (6); everything at full price (7). v0 really writes a whole letter – the decision is
only in the three lines at its end. In the code, v0's four calls are written out one by one.

**Lever 2 · Schema.** They add `"reason": {"type": "string", "enum": REASONS}` and put `"reason"`
in `required`. Hint ladder: (1) look at how `decision` is defined; (2) the list is `REASONS`;
(3) don't forget `required`.

**Lever 3 · Caching.** `build_request` should return
`[{"type": "text", "text": HANDBOOK, "cache_control": {"type": "ephemeral"}}]` as system and
the date + `claim_text(claim)` as `claim_part`. The name isn't needed any more. Hint ladder:
(1) "What is the very first thing in the request, and does it change per claim?" (2) system can be
a list of blocks; (3) the block format from the hint. If both requests show cache read 0, something
before the handbook still changes. Caches last 5 minutes and are per model.

**Lever 4 · Routing.** In Lab 2, Haiku runs without thinking (set once in the setup cell via
`lab.make_client(..., haiku_thinks=False)`) – the fastest and cheapest option. The cell first runs every
claim on Haiku and on Sonnet, so the person sees which claims Haiku gets wrong; then they write
`pick_model`. Expected rule: web form + dropdown "changed my mind" → `lab.HAIKU` (R-01, R-02, R-06,
R-07, R-13), everything else → `lab.SONNET`. Why: for those web forms the shop system has already
worked out the days since delivery and the refund. Emails and "other" cases have to be worked out:
R-11 (whole order by email – look up two prices, add shipping), R-12 (two bags, one opened – the system
amount assumes the whole return and is wrong, the answer is 14.90), R-14 (frother "rinsed whole under
the tap" – that includes the handle, so it's misuse). In testing Haiku got all simple form claims right
and those three (plus R-10, also an email) wrong every time; Sonnet got everything right. The cell needs
Lever 2 and 3 to be done. The simple form claims are all free-shipping orders on purpose: Haiku without
thinking leaves out refunded shipping, even when the form shows the right total.

**Lever 5 · Streaming.** It doesn't make calls finish sooner. The cell streams v0's letter (text
appears well before it's complete) and the short JSON record (first and last token almost
together – expected, not a bug).

**Lever 6 · Parallel.** Typical result: sequential ≈ 45 s, parallel ≈ 12 s. Parallel without warming
writes the cache for nearly every claim; warming first writes it once.

**Lever 7 · Batch.** 50 % off for anything that can wait. Company gateways often don't offer the
Batch API (`lab.via_gateway`); the cost effect is the same.

**Part 5 · Sprint.** Suggested order: `one_call` → `structured` → `cache` → `routing` → `workers`.
The scorecard shows two numbers against v0: how many times cheaper and how many times faster,
counted only at ≥ 90 % accuracy. A fully optimised run reaches 100 % accuracy, roughly 120×
cheaper and 30× faster (December 2026 test run). If accuracy drops below 90 %, look at which claims fail – usually R-11, R-12 or R-14 when Haiku does
everything (`"model": "haiku"`), or a schema without `reason`. `effort: "low"` saves tokens and usually keeps
accuracy. Settings identical to v0 show the recorded run instead of calling the API.
The holdout (H-01 reject – too late, H-02 misuse, H-03 misuse – pepper in the grinder) is for the end
only – no tuning against it.

**Charts.** Every scorecard run on the sample claims is kept in `RUN_HISTORY`; the cell after the
scorecard plots all runs against v0 (free, no API calls). The ⭐ "lever by lever" cell switches the
levers on one after another and plots the result – it only runs with `RUN_LADDER = True` (≈ $0.80,
≈ 6 min, because the first two steps still use Opus). The axis is logarithmic, because the levers
multiply; hatched bars are runs below 90 % accuracy.

## Maintaining the labs

Only relevant for the instructor. If there is an `instructor/` folder in the repo (it exists only on the
instructor's computer and is never pushed), it holds the slides and these scripts:
- After editing a lab notebook, run `python3 instructor/tools/build_solutions.py` (add `eval` or
  `inference` to rebuild only one lab). It rebuilds the `*_solution.ipynb` files by swapping the ✏️
  cells; it stops if a ✏️ cell no longer matches.
- `instructor/tools/run_notebook.py <notebook>` runs a notebook top to bottom in the terminal (it calls the API).
- `instructor/tools/record_v0_baseline.py` re-records `02_inference/v0_baseline.json` (≈ $2, ≈ 9 min).

If the folder isn't there, the person is a participant – don't mention it.
