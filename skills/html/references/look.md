# 纸面视觉

借 Kami 的纸面约束，用在屏幕上的解释页。目标是中文好读、层级稳，不是再发明一套皮肤。

来源：tw93/Kami 的纸面颜色和间距。屏幕页不跑 WeasyPrint。中文字体不用 Kami 的衬线栈。

## 颜色

浅色是默认纸面。深色用 Kami 的暖黑，不另配一套冷色。

```css
:root {
  --parchment: #f5f4ed;
  --ivory: #faf9f5;
  --warm-sand: #e8e6dc;
  --near-black: #141413;
  --dark-warm: #3d3d3a;
  --olive: #504e49;
  --stone: #6b6a64;
  --brand: #1B365D;
  --brand-light: #2D5A8A;
  --brand-tint: #EEF2F7;
  --tag-bg: #E4ECF5;
  --border: #e8e6dc;
  --border-soft: #e5e3d8;
  --page: var(--parchment);
  --surface: var(--ivory);
  --text: var(--near-black);
  --muted: var(--olive);
}

@media (prefers-color-scheme: dark) {
  :root {
    --page: #141413;
    --surface: #30302e;
    --text: #f5f4ed;
    --muted: #c2c0b6;
    --border: #3d3d3a;
    --border-soft: #30302e;
    --brand: #8aa4c7;
    --brand-tint: #243044;
    --tag-bg: #243044;
  }
}
```

规则：

- 页底用 `--page`，不要纯白，不要冷灰。
- 墨蓝是唯一彩色强调，面积大约不超过页面的 5%。
- 灰必须偏暖。不要 `#f3f4f6`、`#6b7280` 这类冷灰。
- 标签底用实色，不用 `rgba()`。
- 层次靠细分隔线和留白。需要阴影时只用细环或很轻的一层，不用硬投影。
- 警告可以用 Kami 的暖褐，但解释页默认不必上警告色。

若页面提供深浅切换，用 `data-theme="light"` / `data-theme="dark"` 覆盖系统偏好，两套都要能读。

## 字体

中文页整页一套无衬线。优先 Noto Sans SC，没有就回退微软雅黑，再回退等线。不要用仓耳今楷、宋体、楷体，也不要用 Inter。不要把 Kami 目录里的楷体文件复制进交付页，那是商用字体。不要引 Google Fonts。

```css
--sans: "Noto Sans SC", "Microsoft YaHei", "DengXian", sans-serif;
--serif: var(--sans);
--mono: "JetBrains Mono", "SF Mono", Consolas,
        "Noto Sans SC", "Microsoft YaHei", monospace;
```

英文页也走同一套无衬线。中英混排仍走中文栈。SVG 图内文字用同一字体栈。

屏幕字号：

| 角色 | 大小 | 行高 |
|---|---|---|
| 标题 | 32-40px | 1.15-1.25 |
| 节标题 | 22-26px | 1.25 |
| 导语 | 17-18px | 1.6 |
| 正文 | 16px | 1.6-1.65 |
| 注释、图注 | 13-14px | 1.45 |
| 标签 | 12px | 1.35 |

正文不小于 16px，注释不小于 12px。标题字重 500，正文 400。不要 700 以上的假粗。中文页不用斜体。

数字用 `lining-nums tabular-nums`。正文行宽大约 40em，表和图可以更宽。

## 间距和形状

间距按 4px 的倍数走。节与节之间留够，不要靠卡片堆出层次。

圆角最大 8px。不要大圆角胶囊按钮，不要三张等宽摘要卡当默认开场。

表：先靠行距分开，再用 `--border-soft` 细线。表头文字用 `--text`，随深浅主题切换，不要给整表铺墨蓝。

选中态用墨蓝底或墨蓝边，未选中保持纸面。焦点环清楚可见。

## 动效外观

动画仍用纸面颜色。当前步骤用墨蓝，轨迹用暖灰或墨蓝细线。不要发光、不要彩色粒子、不要循环闪烁。过渡只改变当前讲解需要的位置、高亮或柱高。

## 禁止

- 第二强调色、渐变英雄区、冷色深色模式
- 表情符号当章节标
- 为装饰而存在的图标
- 斜体中文、超大字重、硬阴影
- 与讲解无关的入场动画、视差、自动循环播放
