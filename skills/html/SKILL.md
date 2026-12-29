---
name: html
description: Explains a topic as one self-contained HTML page with Kami-like paper colors and Noto Sans SC Chinese type, using SVG animation and dynamic charts when they make sequence, change, or quantity easier to see. Use when the user asks to explain something with HTML, or invokes html. Not for resumes, slide decks, landing pages, or restyling an existing product site.
disable-model-invocation: true
---

# HTML Explain

把一件事讲清楚，做成一页可直接打开的 HTML。视觉借 Kami 的纸面颜色和间距；中文字体用 Noto Sans SC。解释结构和交互按读者要回答的问题来定。能用 SVG 动画或动态图表把过程、变化、数量讲清楚时，优先用它们，而不是只靠静态图和段落。

只在用户明确要求用 HTML 解释，或点名本 skill 时运行。复杂问题本身不够触发。

纸面颜色和间距来自 [tw93/Kami](https://github.com/tw93/Kami)（MIT）。中文字体不用 Kami 的仓耳今楷、宋体或楷体栈。本 skill 不调用 Kami 的模板、脚本或 PDF 流程，也不附带 Kami 的商用字体文件。

## 先读什么

按任务读最少的文件：

- 每次都读 [references/explain.md](references/explain.md) 和 [references/look.md](references/look.md)
- 需要图、表、架构、流程、对比时，再读 [references/diagrams.md](references/diagrams.md)
- 题目涉及过程、状态变化、消息往来、数量变化时，再读 [references/motion.md](references/motion.md)

## 工作顺序

1. **确认题目。** 读者是谁，读完应能回答哪一个问题。用户给了材料就以材料为准；涉及产品、版本、数字、架构事实时先查来源，不编。
2. **选定解释结构。** 按 `explain.md` 选一种主结构。一页只服务一个主问题。
3. **决定图和动效。** 关系、流程、状态、数量，优先考虑 SVG 图。过程随时间展开、状态切换、数值对比或趋势变化时，优先做成可播放、可步进的 SVG 动画或动态图表。细则见 `diagrams.md` 和 `motion.md`。
4. **写一页 HTML。** 单文件，CSS 和必要的 JS 内联。不依赖构建，不引 Google Fonts、图表库 CDN 或其他外部脚本。页面语言跟用户提问的语言走。写到当前工作目录下的 `.tmp`；没有这个目录就先创建。文件名用题目的短横线英文或拼音。用户指定了路径就用用户的。
5. **打开检查。** 有浏览器就看宽屏和窄屏，播放、暂停、步进一遍，看控制台。修裁切、重叠、对比不足、横向溢出，以及动画停住后读不懂的情况。
6. **交付。** 检查通过后，立刻用系统默认浏览器打开该 HTML，不要只把路径留给用户去点。Windows 用 `Start-Process`，macOS 用 `open`，Linux 用 `xdg-open`，路径用 `.tmp` 里那份文件的绝对路径。回复里仍给出 HTML 的绝对路径，并用两三句话说明这页怎么组织、动画或图表在解释什么。

## 硬约束

- 用真内容。不写占位段落，不编数字，不把示意图画成官方原图。
- 缺关键事实就标出缺口，或问用户；不要用猜测填上。图表没有可靠数据就不要画动态图。
- 中文页用 `look.md` 的纸面 token 和字体栈。不要另起一套配色。
- 动画和动态图表只解释过程、因果、状态或数量。循环闪烁、视差、入场装饰不要。
- 动画必须能暂停、能步进；停住或系统要求减少动效时，图仍要能读懂。
- 用户给了现成页面要改时，只改被指出的问题，不重做整页风格。

## 不要做的事

- 简历、幻灯、落地页、作品集、PDF 排版：那是 Kami 的范围，不是本 skill。
- 把解释页做成后台或可运行的产品界面。
- 为了好看加第二强调色、冷灰、大阴影、表情符号章节标。
