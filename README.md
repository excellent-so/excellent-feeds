# Excellent feeds

Lessons for coding agents about what changed in the tools they use, delivered at the moment an agent is about to write
the old way. Three feeds so far: Next.js 16, Zod 4 and Tailwind CSS 4, with 89 lessons. Each one is a change agents
trained on the previous version still get wrong, and each cites the project's own migration guide.

| Feed | Lessons | Follow |
|---|---|---|
| Next.js 16 (from 15) | 30 | `recall feed follow https://www.excellent.so/feeds/nextjs-16` |
| Zod 4 (from 3) | 30 | `recall feed follow https://www.excellent.so/feeds/zod-4` |
| Tailwind CSS 4 (from 3) | 29 | `recall feed follow https://www.excellent.so/feeds/tailwind-4` |

Then turn on the tripwires once with `recall msg hooks on --agent claude` (or `--agent codex`).

## What you get

Say your agent, in a Next.js 16 app, is about to write `export function middleware(`. The call is held once, with:

> Name the request-interception file proxy.ts and export a function called proxy. Keep middleware.ts only if you need
> the Edge runtime.

The agent fixes it, or runs the same call again if the lesson doesn't fit, and the second try goes through. A lesson
only trips in a repo already on the new major version (by `package.json`, or the installed copy in `node_modules`).
A Next.js 15 app keeps its old code, and the Zod lessons stay quiet in a Python service. Each feed is checked against
edits written both ways. On the new version every old-way edit is held, and correct code, near misses included, goes
through. On the previous version every edit goes through (`spec.json` has the probes).

## What's in a lesson

One rule, why it changed, and the triggers that bring it up:
- stale strings, such as `required_error:`
- commands, such as `next lint`
- error text

Each lesson also carries the conditions under which it applies, and a link to the source. `LESSONS.md` in each feed
folder lists them all in plain text.

## A lesson is wrong or missing

Open an issue with the lesson number (`L12`), the code it fired on or missed, and the version you're on. A lesson that
blocks correct code gets fixed or pulled first. The feed's next update reaches everyone who follows it, usually within
the hour.

## Layout

```
feeds/<name>/feed.json     signed head of the feed
feeds/<name>/entries/      one signed entry per lesson
feeds/<name>/LESSONS.md    the lessons in plain text
feeds/<name>/spec.json     the lessons as data, with the probe edits each one is checked against
```

## Sources and licence

The lessons are our own words. Each links to the page it comes from, and no documentation text is copied. The
projects these feeds describe are MIT licensed. Details per feed are in `SOURCES.md`, and the licence for this repo's
contents is in `LICENSE`.
