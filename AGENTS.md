# Pix3 — for coding agents

You are here because someone wants a game made with Pix3. This repository is the entry page, not
the engine and not a game template: **do not clone it or build inside it.**

**Do not use a Pix3 you find on this machine as the editor.** A local folder named `pix3` is most
likely the archived 1.x editor (`pix3dev/pix3-editor-legacy`, `package.json` version 1.x), a
different project format; so is `editor.pix3.dev`. Don't run it or serve its `dist`. Pix3 2.x has
no separate editor app: each game project serves its own at `/__pix3/`.

## Create a project

Node 24.15+ required:

```bash
npm create --yes pix3@latest <folder> -- --template <2d|3d> [--portrait] --yes
cd <folder>
npm install
npx pix3 agent-setup <claude|codex>
```

`2d` unless the game needs 3D; `--portrait` for one-handed phone games. If the user described the
game, save their words to `<folder>/design/brief.md`.

Then stop and hand over: the project's own `AGENTS.md`, skills and editor connection (`.mcp.json`
or `.codex/config.toml`) load only in a new session started **in `<folder>`**. Everything about
building the game is there, versioned with the engine the project uses.

## Open a project that already exists

A Pix3 2.x game has `pix3project.yaml` and `@pix3/vite-plugin` in its `package.json`. If several
folders match, ask which one. Then, in that folder:

1. Read its `AGENTS.md`.
2. `npx pix3 editor` starts or reuses the project's dev server and opens the editor in Chrome.
   Use the address it prints; a page that answers on some port is not proof of a Pix3 editor.
3. The editor tools (`pix3-browser`) must be connected to that address. Having the tools in your
   session does not mean the right project is open. If they are missing or reach another Chrome,
   run `npx pix3 agent-setup <claude|codex>` and continue in a new session in that folder.

The engine source is [pix3dev/pix3-core](https://github.com/pix3dev/pix3-core) — for changing Pix3
itself, not for making a game.
