---
name: logo-design
description: "Logo 与品牌标志设计：从需求简报、概念、标志类型选择到干净的几何 SVG、光学修正、小尺寸/单色测试与交付变体。用户说「设计个 logo / 想个标志 / 品牌图形」时用。不用于做整套 VI 手册排版。"
metadata:
  version: "today.1"
  today:
    category: design
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write, Bash"
---

# logo-design（标志设计 · Today 改造版）

上游完整流程读 `references/upstream-skill.md`；参考资料在 `references/`，模板在 `templates/`。

## 何时用 / 何时不用

- **用**：设计/重做 logo、wordmark、monogram、图标；出概念方向；审一个 SVG 标志。
- **不用**：整套 VI 手册排版；网页/海报整体视觉。

## 流程

1. **简报**：品牌名、做什么、给谁看、要什么气质、不想要什么、用在哪（App 图标 / 门头 / 名片）。
2. **概念**：给 3 个不同方向（字标 / 字母组合 / 图形 / 抽象 / 徽章），每个一句话说清 idea。
3. **画**：干净几何 SVG，`viewBox` 正方形，网格对齐，路径用轮廓不用描边，文字转曲。
4. **测试**：16px、单色、反白、货架测试（远看是否记得住）。
5. **审计**：`python3 scripts/svg_audit.py logo.svg`，FAIL 项必须改，WARN 项说明取舍。
6. **交付**：主标 + 单色 + 反白 + 小尺寸，附颜色值与字体。

## 规则

- logo 是标识不是插画：越少元素越好。
- 一个概念，一个焦点；不要渐变堆叠。
- SVG 自包含、不引外部字体。
