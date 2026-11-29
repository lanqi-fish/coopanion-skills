# coopanion-skills

Hard-won Agent Skills for Coopanion / Cortico — so you don't have to step in the same pits twice.
Coopanion / Cortico 的 Agent Skill：被反复踩出来的坑，能绕就绕过去。

Every folder here is one skill: a single `SKILL.md` (plus `references/` when it gets thick).
Drop it into `~/.claude/skills/` — or the equivalent folder of Cursor / Trae / OpenCode — and it works.

这里的每个文件夹就是一个 skill：一个 `SKILL.md`（资料多了才加 `references/`）。
放进 `~/.claude/skills/`（或 Cursor / Trae / OpenCode 对应的目录）即可使用。

## Skills

| Skill | What it's for / 什么时候用 |
|---|---|
| [`diagnose-extension-load-failure`](./skills/diagnose-extension-load-failure/) | An extension installs but never loads, its tools vanish, or a copied second instance never shows up. / 扩展装了不生效、工具消失、复制一份做第二实例却不出现 |
| [`run-two-qq-accounts`](./skills/run-two-qq-accounts/) | Two QQ accounts online in one desktop pet: duplicate the QQ world, keep the ports and tokens straight, survive a restart. / 同时挂两个 QQ 号、复制世界当分身、重启后 `WS未连接` |

## Usage / 用法

```bash
git clone https://github.com/lanqi-fish/coopanion-skills.git
cp -r coopanion-skills/skills/* ~/.claude/skills/
```

## Conventions / 写法约定

- One skill per folder, `SKILL.md` at its root. / 一个 skill 一个文件夹，`SKILL.md` 放在根上
- Frontmatter needs only `name` + `description`; `name` is kebab-case. / frontmatter 只需 `name` 和 `description`，名字用 kebab-case
- Say clearly **when to use it** — that's all the agent sees before loading. / 写清楚**什么时候用**，agent 加载前只看得到这句话
- Thick material goes into `references/`, not into `SKILL.md`. / 厚资料放 `references/`，别把 `SKILL.md` 写成小说

## License

MIT — see [LICENSE](./LICENSE).
