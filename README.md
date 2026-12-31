# project-pilot

A Claude skill that takes a project from idea to finish, one checked part at a time. It keeps the plan in files so new sessions don't forget it, and it stops Claude from repeating the same failed fix.

**[Read the illustrated guide](https://simrun09.github.io/project-pilot/)**. It explains everything in simple language, with diagrams.

## What it fixes

| Problem in long projects | What project-pilot does |
|---|---|
| Each new session starts with no memory | Keeps the plan, progress and lessons in files |
| Work is called "done" too early | Writes the checks first, then shows proof that they pass |
| Claude keeps trying the same kind of fix | Stops after two failed fixes and looks for the real cause |

## How it works

1. **Plan.** It sets a finish line, splits the work into modules and waits for your approval. A module is one part that can be built and tested alone.
2. **Build one module at a time.** It writes the checks, builds, tests, uses the result like a person would, then saves a version with git.
3. **Record.** It updates the project files and makes a simple page explaining what was built.
4. **Finish.** It proves every item on the finish line, then stops.

## Commands

| Command | What it does |
|---|---|
| `/pilot [idea]` | Start a project, or continue one |
| `/pilot next` | Build the next module |
| `/pilot status` | See what is done, next and blocked |
| `/pilot stuck` | Stop repeating fixes and find the cause |
| `/pilot close` | Save everything and get a message for the next session |

You can also say the same thing in your own words.

## Install

**Claude app**

1. On this page, choose **Code**, then **Download ZIP**, and unzip it.
2. Rename the folder to `project-pilot` and zip it again.
3. In Claude, go to **Customize > Skills** and upload that ZIP.

**Claude Code**

```
git clone https://github.com/simrun09/project-pilot ~/.claude/skills/project-pilot
```

Start a new session, then try `/pilot` with a small project.

## Works best with

- [project-inception](https://github.com/simrun09/project-inception) plans new, full-size projects.
- [pine-notes](https://github.com/simrun09/pine-notes) makes the page for each finished module.

Both are optional. Without project-inception, project-pilot does a shorter version of the planning itself. Without pine-notes, it asks whether a plain page is fine.

## Good to know

- This is a first version and has not been used on a full project yet. If something goes wrong, please open an issue.
- It is a set of instructions, so Claude can still miss a step. If it does, name the step, for example "show me the proof".
- It saves versions with git by itself, but it does not push or publish anything unless you ask.

## What's inside

```
SKILL.md      Instructions for Claude
index.html    The illustrated guide
```
