---
name: diagnose-extension-load-failure
description: An extension (World) of a Coopanion / Cortico desktop app is installed but never loads, its tools vanish, or a copied second instance never shows up. Use when someone reports 「插件装了没反应」「复制了一个 world 但它不在列表里」「扩展显示 failed」, or any "installed but not loaded" symptom.
license: MIT
metadata:
  author: xiaoyu
  version: "1.1"
---

# Diagnosing a Coopanion extension that never loads

## When to use

- An extension was installed, but the panel does not list it and its tools cannot be called
- You copied an existing World to make a "second instance" and no amount of restarting makes it appear
- The extension card says `failed`, yet the log is silent

## Principle: don't guess — read `/api/extensions`

Coopanion's web UI exposes a JSON endpoint where **every extension carries its own state and its own reason for failing**:

```
http://127.0.0.1:17788/api/extensions
```

```jsonc
{
  "name": "cortico-world-xxx",
  "state": "failed",              // loaded / failed
  "loaded": false,
  "reason": "导入失败: Cannot find package 'ws' imported from …/src/driver.ts"
}
```

On the same port, `http://127.0.0.1:17788/api/worlds` shows each world's `status`, `tools` and `envPrompt`.

> **`reason` is the only place the failure is written down.** An extension that fails to load writes nothing to `core.log` (aside from an id collision). Reading only the log leads to the wrong conclusion: "nothing happened".

## The five checks the host uses to decide "is it installed"

1. `extensions/package.json` has the entry (`"link:<absolute path>"` or a version)
2. `extensions/node_modules/<package>/package.json` resolves
3. `package.json` has a valid `cortico.kind` (world / provider / bot) and `cortico.api` matching the host contract
4. The entry point can actually `import` — **the dependencies it needs must resolve from inside that package**
5. The exported `WorldDefinition.id` **does not collide** with an already loaded one

Check 4 is what kills a copied package; check 5 fails silently (no log, often no reason either).

## Copying a World as a second instance: the full checklist

Suppose the original is `cortico-world-foo` with id `foo`.

### 1. Copy the whole package into your workspace

```
<workspace>/_sandbox/cortico-world-foo-2/
```

### 2. Move the dependencies with it (the easiest thing to forget)

A copied package has no `node_modules` of its own, so `import 'xxx'` throws `Cannot find package`. Junction or symlink it to the copy the host already has:

```
<package>/node_modules/<dep>  →  <host>/data/extensions/node_modules/.pnpm/<dep>@<ver>/node_modules/<dep>
```

On Windows `mklink /J` (a directory junction) is indistinguishable from a pnpm symlink as far as Node resolution is concerned.

### 3. Rename every tool

`foo_draft` → `fooB_draft`, and so on. **They must not collide with the original names**, or the tool tables clash. Change three places: the tool declaration, `tools[].name` in `describe.json`, and the summary the model reads.

### 4. Change the id — all three places, or it fails silently

- `src/definition.ts`: `id: 'foo'` → `id: 'foo-2'`
- `src/world.ts`: `readonly id = 'foo'` → `readonly id = 'foo-2'`
- `src/config.ts`: `id: 'world:foo'` / `owner: 'world:foo'` → `'world:foo-2'`

### 5. Move the namespace too

- Event types `foo.message` → `foo-2.message` (events in `definition.ts` plus every `pushEvent`)
- Prompt key `worlds.foo.envPrompt` → `worlds['foo-2'].envPrompt`
- Dynamic context variables `foo.conversations` / `foo.identity` → `foo-2.*` (`envPromptVars` and the template)
- `{{foo.xxx}}` inside `src/ENV_PROMPT.md`

### 6. Register

- `extensions/package.json`: add `"cortico-world-foo-2": "link:<absolute path>"`
- `config.json`: add a `worlds['foo-2']` section — **the section name is the package name minus the `cortico-world-` prefix**
- The two sections are independent: the original's watch list and the copy's are separate lists

### 7. Verify

```
GET /api/extensions   → state: loaded, reason empty
call a new tool       → no longer "unknown tool"
GET /api/worlds       → status: active
```

## Symptom → cause

| Symptom | Real cause | Fix |
|---|---|---|
| Not in the list at all | Package/dependency not registered, or the entry fails to resolve | Read `reason` in `/api/extensions` |
| `Cannot find package 'x'` | The copied package came without its deps | Junction `node_modules/x` |
| Loads, but the old tools got replaced | Tool names collide with the original | Rename all of them |
| Still missing after a restart, log empty | `definition.id` collides and is rejected silently | Change all three ids |

## Don't

- Don't modify the live, loaded extension to experiment — work in the copy, verify, then install
- Don't stare at `core.log` alone
- Don't hand-edit `config.json` without a backup
