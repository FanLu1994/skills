# skills

我自己编写或收藏的 Agent Skills，以及常用的 prompt 片段。

- `skills/`：每个子目录是一个 skill，可通过 `npx skills` 安装
- `prompts/`：prompt 片段，不参与安装

## 安装

需要 Node.js 22.20 或更高版本。

```bash
# 选择要安装的 skill 和 Agent（交互式）
npx skills add FanLu1994/skills

# 只安装某一个 skill
npx skills add FanLu1994/skills --skill readback

# 安装到全局（所有项目可用），并指定 Agent、跳过确认
npx skills add FanLu1994/skills --skill readback -g -a cursor -y

# 更新已安装的 skill
npx skills update
```

不加 `-g` 时安装到当前项目；`-a` 可指定 `cursor`、`claude-code`、`codex` 等 Agent。

## Skills

| Skill | 启动方式 | 说明 |
|-------|---------|------|
| [codemap](skills/codemap/SKILL.md) | 自动 | 在项目根目录维护 `codemap.md`（功能 → 代码路径的索引）。改代码前先查索引定位文件，改代码后检查索引是否需要更新；首次使用时自动生成索引，并在 `AGENTS.md` 中加入使用提醒。 |
| [grill-me](skills/grill-me/SKILL.md) | 手动 `/grill-me` | 围绕一个方案或想法连续追问：把决策画成树，每轮只问当前能回答的问题并给出建议答案，直到没有未决项。 |
| [html](skills/html/SKILL.md) | 手动 `/html` | 把复杂回答做成一页 HTML：模型写 Markdown 草稿，自带 CLI 负责排版和图表。需要 Node.js 20 或更高版本。 |
| [name-it](skills/name-it/SKILL.md) | 自动 / 手动 `/name-it` | 用外行话描述需求时，先告诉你这在该领域叫什么、有哪些成熟方案，以及你的需求与它们的差异，然后停下等你选方向。 |
| [readback](skills/readback/SKILL.md) | 手动 `/readback` | 用 Agent 自己的话复述需求：目标、原因、范围、约束、完成标准，以及需要你确认的歧义，确认一致后再动手。 |

“手动”的 skill 通过 frontmatter 中的 `disable-model-invocation: true` 禁止自动调用。这个字段不在 [Agent Skills 规范](https://agentskills.io/specification) 中，Cursor、Claude Code 支持；其他 Agent 可能会忽略它。

## 引用

| Skill | 来源 | 许可证 | 改动 |
|-------|------|--------|------|
| grill-me | [mattpocock/skills](https://github.com/mattpocock/skills) 中的 `grill-me` 与 `grilling`（提交 `665a2d04`） | MIT，见 [LICENSE](skills/grill-me/LICENSE) | 上游 `grill-me` 只负责调用 `grilling`，这里把 `grilling` 的正文合并进 `grill-me`，并合并两者的描述 |
| html | [QingYunA/answer-me-with-html](https://github.com/QingYunA/answer-me-with-html) 中的 `answer-me-with-html`（提交 `0cb929d`） | MIT，见 [LICENSE](skills/html/LICENSE)；内嵌 Bangers 字体为 SIL OFL 1.1，见 [OFL-Bangers.txt](skills/html/licenses/OFL-Bangers.txt) | 目录和调用名改为 `html`；改为必须手动触发，去掉主动出页和 always-on |

其余 skill 为原创。
