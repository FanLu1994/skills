---
name: codemap
description: 维护项目根目录的 codemap.md，即“功能 → 代码路径”的索引，让 Agent 先查索引再定位代码，减少搜索。Use when locating code for a feature before editing, after modifying code (to check whether codemap.md needs updating), or when the user mentions codemap, 代码地图, or 代码索引.
---

# Codemap

`codemap.md` 位于项目根目录，按功能记录相关代码路径。它是索引，不是文档：只回答“这个功能的代码在哪”。

## 首次使用

满足任一条件即执行初始化，已满足的步骤跳过：

1. **根目录没有 `codemap.md`**：扫描项目，按下方格式生成。
2. **`AGENTS.md` 中没有 `<!-- codemap:start -->` 标记**：把下面整段原样追加到 `AGENTS.md` 末尾；文件不存在则新建。

```markdown
<!-- codemap:start -->
## Codemap

本项目在根目录维护 `codemap.md`，记录功能到代码路径的索引。

- 查找或修改代码前，先读 `codemap.md`，按索引定位相关文件；索引中找不到或路径已失效时再搜索代码。
- 每次修改代码后，检查 `codemap.md` 是否需要更新，规则见 codemap skill。
<!-- codemap:end -->
```

## 查找代码

1. 读 `codemap.md`，找到对应功能，直接打开列出的路径。
2. 功能不在索引里，或路径已不存在：搜索代码定位，完成任务后把结果补进索引。

## 修改代码后检查

出现以下任一情况，同步更新 `codemap.md`：

- 新增、删除、重命名或移动了文件
- 新增或删除了一个功能
- 某个功能的入口文件或关键文件变了
- 代码从一个功能挪到了另一个功能

只改函数内部逻辑、不影响上述内容时，不需要更新。

## codemap.md 格式

```markdown
# Codemap

## <功能名>
<一句话说明这个功能做什么>

- `path/to/entry.ts` — 入口，`handleLogin()`
- `path/to/service.ts` — 核心逻辑
- `path/to/dir/` — 相关组件
```

编写规则：

- 按功能组织，不按目录罗列；一个文件可出现在多个功能下。
- 路径相对项目根目录，使用 `/`。
- 每条一行：路径 + 一句作用说明；必要时附关键函数或类名。
- 只收入口和关键文件；同类文件多时写目录。
- 跳过依赖、构建产物、生成代码（如 `node_modules/`、`dist/`）。
- 不写实现细节和时间戳，保持简短，内容变化交给 git 追踪。
