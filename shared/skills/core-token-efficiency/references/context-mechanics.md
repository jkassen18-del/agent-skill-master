# How Codex context works

Check current behaviour with `/status` and the official docs; details evolve between versions.

## What is in context, and when
| Content | When it loads | Cost implication |
|---|---|---|
| System prompt and built-in tool definitions | Every turn | Fixed overhead |
| MCP server tool definitions | Every turn (unless the client defers them behind a tool search) | Each connected server adds its schemas; disconnect servers you don't use in this project |
| `~/.codex/AGENTS.md`, then `AGENTS.md` in each directory from the repo root down to the working directory | Session start, every turn | Keep each short; loading stops at 32 KiB combined by default (`project_doc_max_bytes`) |
| `AGENTS.md` below the working directory | Not loaded at start | Start the session in that directory, or tell the agent to read the file |
| Skill names and locations | Session start | Capped at about 2% of the window; descriptions are left out by default, so the name must state the job |
| Skill `SKILL.md` body | When the skill is invoked | Keep the core procedure here, ~60-150 lines |
| Skill `references/*.md` | Only when read | Put long checklists, templates, examples here |
| Conversation: your messages, tool calls, tool results, replies | Accumulates until compaction | The largest variable cost; tool output dominates |
| Subagent work | In the subagent's own window | Parent receives only the final report |

## Compaction and clearing
- `/compact`: replaces the conversation with a summary. First write down what must survive, for example failing test names, API contract decisions and remaining TODOs.
- Auto-compaction triggers near the window limit and can happen mid-task; compact earlier at a clean breakpoint instead.
- After compaction, exact file contents and earlier tool output are gone; re-read targeted ranges rather than trusting memory of them.
- `/new`: empty conversation, same project instructions. Use between unrelated tasks; save a handover note first if work continues later.
- Resuming an earlier session restores its context; start fresh instead if most of it is stale.

## AGENTS.md hygiene
- Include: build/test/lint commands, repo layout in a few lines, conventions an agent would not guess, hard rules (safety, attribution, branches), pointers to deeper docs.
- Exclude: things discoverable from code in one grep, long style guides, generic advice, changelogs, duplicated README content.
- Target well under ~200 lines per file; prefer "Read `docs/x.md` when Y" pointers.
- Move situational rules into skills (loaded on use) or subdirectory AGENTS.md files.

## Subagent economics
Use a subagent when:
- The work reads many files or long outputs and you need only the conclusion.
- Tasks are independent and can run in parallel (for example reviewing 5 modules).
- You want an unanchored second opinion (give it the code, not your conclusion).

Don't use one when:
- You already know the 1-3 files; reading them yourself is cheaper.
- The task needs back-and-forth with the user or shared evolving state.
- The brief would be longer than doing the work.

Brief = goal, scope (files/dirs), what is already ruled out, exact output format and length cap. Ask for `path:line` evidence so results are verifiable.

## Output-heavy commands: lean versions
| Instead of | Use |
|---|---|
| `cat big.log` | `grep -n "ERROR" big.log \| tail -n 40` |
| `ls -R` / `tree` | `rg --files -g "<pattern>"`, or `tree -L 2` |
| `git log -p` | `git log --oneline -n 20`, then `git show <sha> -- path` |
| `git diff` on a big change | `git diff --stat`, then `git diff -- path` |
| Full test suite while iterating | Single test file/name; full suite once at the end |
| Verbose build | Default or `-q`, then rerun failing step verbosely |
| `npm install` logs | `--silent`/`--no-progress`, check exit code |
| Large JSON API response | `jq` to the needed fields |

## Handover note template
```
# Handover: <task>  (<date>)
Goal: <outcome + acceptance criteria>
Branch / state: <branch, uncommitted changes?>
Done:
- <change> (<files>)
Decisions:
- <decision> - because <reason>
Findings (verified):
- <fact> (<path:line> or command)
Open issues / risks:
- <issue>
Next steps:
1. <step>
Verify with:
- <exact command> -> expected <result>
Constraints from the user: <must/must not>
```
