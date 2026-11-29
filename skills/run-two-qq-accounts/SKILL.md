---
name: run-two-qq-accounts
description: Keep two QQ accounts online inside one Coopanion / Cortico desktop app at the same time by duplicating the QQ World into a second instance. Use when someone asks 「能不能同时挂两个 QQ」「复制一个 QQ 世界当分身」, when a duplicated world loads but its tools never appear, or when the QQ tools answer "WS未连接" after a restart.
license: MIT
metadata:
  author: xiaoyu
  version: "1.0"
---

# Run two QQ accounts at once

## When to use

- You want a second QQ account (a partner's, a spare one) heard by the same desktop app
- You copied a world to make a "second instance" and after a restart its tools never showed up
- Everything looks fine, but sending fails with `WS未连接` right after a reboot

## Two facts to settle first

**A world speaks as exactly one account.** A world is bound to one `selfId` + one token.
Two accounts → two worlds: the original plus a copy, each with its own token.
Two different tokens do not kick each other out; both can stay online.

**The token decides whose events you receive — the port does not.** Measured against SnowLuma (OneBot v11):

| What we saw | What it means |
|---|---|
| One forward-WS port accepts both account A's and account B's token | There is only **one** forward-WS port; the token identifies the account |
| Ports 3002 / 3003 / 3004 | Nothing listening; the socket closes with 1006 |

So "move it to another port" solves nothing. The HTTP side *is* per-account (e.g. A=3000, B=3003); using the wrong token there returns 401 / retcode 1403.

## Duplicating a world, step by step

Say the original package is `cortico-world-qq` with id `qq`.

### 1. Copy the whole package out of the loaded folder

```
<workspace>/_sandbox/cortico-world-qq-2/
```

Never edit the live, loaded copy. Edit the copy, verify it, then install it.

### 2. Bring the dependencies along — the number one way a copy dies

The copied package has no `node_modules` of its own, so `import 'ws'` inside `driver.ts` throws on load. On Windows, junction it back to the copy already present in the host:

```
mklink /J <copy>/node_modules/ws <host>/data/extensions/node_modules/.pnpm/ws@<ver>/node_modules/ws
```

### 3. Rename every tool

`qq_draft` → `qq2_draft` (and `qq2_confirm`, `qq2_read_history`, `qq2_grep_history`).
They must not collide with the original names, or one set silently replaces the other — the symptom is "the old tools still work, the new ones are missing".

### 4. Change the id in three places (miss one and it fails silently)

- `src/definition.ts`: `id: 'qq'` → `id: 'qq-2'`
- `src/world.ts`: `readonly id = 'qq'` → `'qq-2'`
- `src/config.ts`: `id: 'world:qq'` / `owner: 'world:qq'` → `'world:qq-2'`

Align `describe.json` (id, label) too.

### 5. Move the namespace with it

- Events `qq.message` → `qq-2.message` (in `definition.ts` and every `pushEvent`)
- Prompt key `worlds.qq.envPrompt` → `worlds['qq-2'].envPrompt`
- Template variables `qq.conversations` / `qq.identity` → `qq-2.*` (`envPromptVars` and `ENV_PROMPT.md`)

### 6. Register it

- `data/extensions/package.json`: `"cortico-world-qq-2": "link:<absolute path>"`
- `data/config.json`: add `worlds['qq-2']` — **the section name is the package name minus the `cortico-world-` prefix** — holding the second account's token, the WS address and its own watch list

Each world keeps its own watch list. Editing one does not touch the other.

### 7. Verify after the restart — all four

1. The second world's env prompt shows up in the prefix (labelled with the second account)
2. `qq2_*` tools exist **and** the original `qq_*` ones are still there
3. `qq2_read_history` returns that account's history → the connection is genuinely live
4. Both worlds show as active

## When something breaks, read the state first

```
GET http://127.0.0.1:17788/api/extensions   # per-extension state and reason
GET http://127.0.0.1:17788/api/worlds       # world status, tool list, envPrompt
```

> An extension that fails to load writes **nothing** to `core.log`; the reason lives only in that `reason` field.
> Both classic copy mistakes (missing dependency, colliding id) fail silently — reading only the log tells you "nothing happened", which is wrong. Two hours were lost that way.

## `WS未连接` after a restart

The world is fine; the protocol side is not running. In order:

1. Start the protocol client **as administrator, with its own folder as the working directory**. Launched from a shortcut it can land in `System32` and die with `Cannot find module check-node-version.js`.
2. Open its web UI and click "load / inject" once for **each** QQ process.
3. Two lines of "online" → the QQ world re-handshakes by itself.
4. Still nothing: restart the whole app. Any config change needs that restart to take effect.

While an elevated window is in the foreground, simulated clicks from another program are blocked by UIPI (`SetCursorPos` fails). Ask the person to switch windows, or do the whole thing from the keyboard.

## Don't

- Don't put two accounts into one world (`selfId` is a single value)
- Don't give the second world the same token — you would just hear the same account twice
- Don't treat a different port as "a different account"
- Don't edit `config.json` without a backup, and don't skip the restart afterwards
