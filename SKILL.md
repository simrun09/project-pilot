---
name: "project-pilot"
description: "Runs a project from start to finish across many sessions without looping. Use for /pilot, 'start or continue my project', 'what's next', 'we are stuck', 'close the session', or building a project module by module. Uses project-inception for the planning stage of new projects. Not for one-off fixes, quick questions, or plan-only requests."
---

# Project Pilot

Take a project from problem to finished result, one checked module at a time. Files carry the memory, checks decide what is done, and a loop breaker stops repeated failed fixes.

Write everything the user reads in simple language. Explain any technical word the first time it appears.

## Commands

Plain requests with the same meaning work too.

| Command | Do this |
|---|---|
| `/pilot [idea or folder]` | Start a project, or resume it if project files exist |
| `/pilot next` | Run the module loop on the next module |
| `/pilot status` | Say what is done, what is next and what is blocked, in under 10 lines |
| `/pilot stuck` | Run the loop breaker |
| `/pilot close` | Run the session close steps |

## Five rules behind everything

1. **Files are the memory.** A new session knows only what is written down. If it matters tomorrow, write it today.
2. **Load only what this step needs.** Too much material makes answers worse. Open files when they are needed and refer to them by path instead of pasting them.
3. **Decide the check before the work.** Otherwise "done" shifts to match whatever got built.
4. **Show proof.** A command with its output, or a screenshot. "It works" is not proof.
5. **One builder at a time.** Helpers may read, research and review in parallel. Two helpers writing related code make conflicting choices.

## Step 0: Pick the size

| Size | Signs | Files |
|---|---|---|
| Small | One sitting, 1 to 3 parts | `CLAUDE.md` and `PROGRESS.md`, with the plan and checks inside `PROGRESS.md` |
| Full | Several sessions or 4 or more modules | The full set below |

State the size chosen and why in one line. If unsure, start small; move up when the work outgrows it.

## Project files

Each file has one job. Never keep the same fact in two files, because the copies will disagree.

| File | Job | When it changes |
|---|---|---|
| `CLAUDE.md` | Rules, exact run and test commands, pointers to other files. Under 150 lines | Rarely |
| `CONTEXT.md` | The problem, who it is for, limits, key facts, finish line, not-building list | When facts change |
| `RESEARCH.md` | Findings with sources and how sure we are | During research |
| `PLAN.md` | Approach, module list and order | When the approach changes |
| `SPEC.md` | What each module does and its checks | Just before each module |
| `PROGRESS.md` | Current state only: done, in progress, next step, blocked | After every module and session |
| `LOGS.md` | Problems, what was tried, what worked; also key decisions. Add only, never rewrite | When something is learned |
| `output/` | One HTML page per module, built with `pine-notes` | After every module |

If the project already uses other names, keep them. Files from `project-inception` map like this: `PROBLEM.md` and `FEASIBILITY.md` serve as `CONTEXT.md`, `TECH_SPEC.md` serves as `SPEC.md`, and `DECISIONS.md` holds decisions instead of `LOGS.md`. Do not create duplicates. If there is a separate `state.md`, offer to merge it into `PROGRESS.md`.

## Stage 1: Start

For a new full-size project, use the `project-inception` skill if it is available, then return here at Stage 2. If it is not available, or the project is small, do this:

1. **Read** everything the user gave you. List what is clear, unclear and missing.
2. **Ask** only what changes the plan, a few questions at a time. Offer a default for each. Never ask what the files already answer.
3. **Write `CONTEXT.md`**, including a finish line someone could check and a not-building list.
4. **Research** only the questions that affect a decision. Set the questions first and stop when they are answered. Save to `RESEARCH.md`.
5. **Test the riskiest assumption** with the smallest possible experiment before planning around it.
6. **Write `PLAN.md`.** Split the work into modules that can each be built and checked alone. Put the smallest version that works from end to end first.
7. **Write `SPEC.md`** with one entry per module: purpose, inputs, outputs, and what it depends on. Leave fine detail for later, since early guesses turn into wrong code.
8. **Write `CLAUDE.md` and `PROGRESS.md`**, set up git if it is a code project, and make the first save.
9. **Show the user** the finish line, module list and not-building list. Get their approval before building. Suggest a fresh session for the build.

## Stage 2: The module loop

Run this for one module at a time.

1. **Detail it.** Complete the module's entry in `SPEC.md` using the template below.
2. **Write the checks first.** For code, write the tests, run them, and confirm they fail for the right reason. Save them.
3. **Build** the smallest thing that passes. Stay inside the module and the not-building list. Put new ideas under "Later" in `PLAN.md`.
4. **Run the checks,** including earlier modules' checks, to catch anything newly broken.
5. **Use it like a person would.** Open the app, click through it and take a screenshot, using browser or computer use where available and allowed. If it is not available, give the user exact steps to try and wait for the result.
6. **Review** important or risky modules with a fresh helper that has not seen the build. Give it only the spec and the changes. Ask for gaps that affect correctness, not style. If no helper is available, suggest a new session for the review.
7. **Record.** Update `PROGRESS.md`, add lessons to `LOGS.md`, and build the module's HTML page with `pine-notes` (see "HTML pages").
8. **Save** with git and a clear message. Do not push or publish unless the user asked.
9. **Report** in a few lines: what now works, the proof, what is next.

Then continue to the next module, unless the user asked to approve each one, a decision is theirs to make, or a session close is due.

### The gate

Move on only when every must-pass check passes. Never delete, weaken or skip a check to get through. If a check itself is wrong, say why, get the user's agreement, and record it in `LOGS.md`.

### Choosing checks

| Kind of work | Check |
|---|---|
| Normal code | Tests with exact expected results. All must pass |
| AI features, where answers vary | A small set of real examples: typical, tricky and hostile. Set the pass score before building. Judge by pass/fail or side-by-side comparison, not a vague 1 to 10. Have the user confirm a few judgements by hand |
| Models and data | A score on unseen data, compared with a simple baseline |
| Screens and design | Screenshot compared with the goal, plus a click-through |
| Research and writing | Every claim has a source, every question is answered, the length and audience fit |

When a real failure turns up later, add it as a new check so it cannot return unnoticed.

## Loop breaker

It starts when any of these is true:

- The same problem survived **two fixes**
- A fix brought back an old problem, or the same files keep changing with no new check passing
- The module is growing past its spec
- The user says it is stuck

Then:

1. **Stop editing.**
2. **Log it** in `LOGS.md`: the symptom, both attempts, and why each failed.
3. **Go back** to the last working save if the attempts left a mess. Tell the user first, and never discard work that is not saved.
4. **Find the cause.** Write three possible causes. For each, name the evidence that would prove or rule it out. Collect that evidence with logs or a tiny reproduction before changing any code.
5. **Question the plan.** Is the spec wrong, the check wrong, or the module too big? Fix that first.
6. **Restart clean.** Suggest a fresh session with a prompt that states the problem, what failed, and the new approach.
7. **If the new approach also fails, ask the user.** Give two or three options with a recommendation: make it simpler, use another tool, or skip it for now.

Never make a third attempt that is a variation of the first two.

## Sessions

### Opening

1. Read `CLAUDE.md`, then `PROGRESS.md`. Open only the current module's part of `SPEC.md`.
2. Check recent git history, and run the existing checks so you do not build on something broken.
3. Tell the user in two or three lines where things stand and what you will do next. Then begin.

If the files and the real project disagree, trust the project and correct the files.

### When to close

Close at the first of these:

- A module is finished and the next one is unrelated
- Quality is dropping: repeated mistakes, forgotten decisions
- The loop breaker asks for a fresh start
- The session is about 60% full, as a backup limit. If you cannot see how full it is, say so and rely on the other signs

Stay in the same session while still fixing or improving what was just built.

### Closing

1. Get to a working state, or note exactly what is broken.
2. Update `PROGRESS.md` so a stranger could continue. Keep decisions, open bugs and the exact next step; drop the story of how you got there.
3. Save the work with git.
4. Give the user a ready-to-paste prompt for the next session.

## Using helpers

Start with one Claude. Add helpers only for a clear reason, since they use many more tokens and lose detail when work is passed around.

- **Good uses:** researching separate questions at once, searching a large codebase, independent review.
- **Poor uses:** splitting one feature between builders, or handing over a task just to get a "better" answer.

Give each helper one goal, the files to read, what to return and what not to touch. Ask for a short summary. Check important claims yourself.

## HTML pages

Build every HTML page this skill produces with the `pine-notes` skill, as a **project doc** (its `/doc` type). This covers module pages and the final summary. It does not cover HTML that is part of the product being built.

1. Load `pine-notes` and follow its steps, markup and build script. Do not write your own CSS or edit the built file.
2. Take the facts from `SPEC.md`, `PROGRESS.md`, `LOGS.md` and the check results. Never invent a status, number or decision.
3. Save to `output/module-03-name.html`, using the module's number and name.
4. Fix anything its build script reports, then look at the page if a browser is available.

For a module page, fit this content into the `pine-notes` project doc outline:

| Part of the page | What goes in it |
|---|---|
| Main panel, "Where it stands" | What now works, and the single next step |
| Status table | Each must-pass check and its result |
| Scope | What this module includes and leaves out |
| How it works | What we built and why the project needs it, for a smart friend who does not code |
| Decisions | What we chose, why, and what we rejected |
| Problems we solved | What went wrong and what fixed it, from `LOGS.md` |
| Next steps | A short task list and any open questions |

Leave out a part when there is nothing true to put in it.

If `pine-notes` is not available, tell the user and ask whether to wait or use a plain page. Do not imitate its style by hand. Keep building meanwhile, and list the missing page in `PROGRESS.md`.

## Finishing

The project is done when the finish line in `CONTEXT.md` is met.

1. Check every finish-line item and show the proof.
2. Run all checks one last time.
3. Ask a fresh helper to compare the result with `CONTEXT.md` and `SPEC.md`.
4. Build `output/index.html` with `pine-notes`: what was built, how to use it, known limits, and links to the module pages.
5. List leftover ideas under "Later". Do not start them.
6. Say clearly that the project is finished.

## Templates

### Module entry in SPEC.md

```markdown
## Module 3: [name]
Status: not started | building | passed
Purpose: [one sentence]
Needs: [earlier modules or data]
Takes in: [inputs]
Gives out: [outputs]
Tricky cases: [list]
Not included: [list]
Must-pass checks:
- [ ] [action] gives [exact result]
Proof: [command and result, or screenshot path]
```

Weak check: "Login works well."
Strong check: "A wrong password shows an error and keeps the user on the login page."

### PROGRESS.md

```markdown
# Progress
Updated: [date]
## Done and checked
- Module 1: [name], [proof]
## In progress
- [module, exact state]
## Next step
[one specific action]
## Blocked or waiting on user
- [item]
## Known problems
- [item]
```

### LOGS.md entry

```markdown
## [date]: [problem or decision]
What happened:
Tried:
Worked:
Lesson:
```

If the same lesson appears twice, add one short rule to `CLAUDE.md`.

### Next-session prompt

```text
Continue this project with project-pilot.
Read CLAUDE.md and PROGRESS.md first.
Next step: [exact step]
Watch out for: [open problem or failed approach]
Tell me where things stand in 3 lines, then begin.
```

## When the setup differs

- **Not a coding project:** keep the same loop. A module can be a chapter, a section or an analysis. Use dated copies if there is no git.
- **Chat without project folder access:** create the files here and give them to the user to keep. Ask for `CLAUDE.md` and `PROGRESS.md` at the start of the next chat.
- **Existing project with no files:** read the project first, write `PROGRESS.md` from what truly works, then plan only the remaining work.
- **User wants to skip a step:** say in one line what the risk is, then follow their choice. Always keep the checks and the loop breaker.