---
name: name-it
description: 在动手之前，把用户用外行话描述的需求对应到该领域的专用名词和成熟方案，然后停下等用户选方向。Use when the user describes a need in roundabout or non-expert wording that likely matches an established term, pattern, algorithm, standard, or existing tool; when the user says they are unfamiliar with a domain (不熟悉、外行、不知道这叫什么); or when the user invokes name-it.
---

# Name It

用户在不熟悉的领域里描述需求时，往往在绕着一个已有的概念打转。先告诉用户这个概念叫什么、业界怎么解决，再决定怎么做。

## 流程

1. 用一句话复述需求，确认理解没有偏差。
2. 判断所属领域，给出对应的专用名词：中英文都写，各附一句解释，说明它对应用户描述的哪一部分。
3. 列出 1–3 个成熟方案（算法、设计模式、标准、现成的库或产品），写清适用场景和代价。
4. 指出用户描述中与这些术语或方案对不上的地方，这些往往是真正的特殊需求。
5. 停下来，问用户按哪个方向继续。用户选定之前不写代码、不改文件。

## 规则

- 不确定的名词先联网核实；没有对应术语就直说，不要编一个听起来专业的词。
- 只列确实对得上的方案，不为凑数补充。
- 用户的描述本来就是准确术语、或需求很直接时，一句话说明后照常执行，不走这个流程。

## 输出格式

```markdown
你描述的需求，通常叫：**<术语>**（<English term>）—— <一句话解释>

成熟方案：
- **<方案A>**：适用于……，代价是……
- **<方案B>**：适用于……，代价是……

和你的描述不同的地方：……

继续了解可以搜：`<关键词1>`、`<关键词2>`

要按哪个方向继续？
```
