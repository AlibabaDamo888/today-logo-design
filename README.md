# today-logo-design

```yaml
skill: logo-design
repo: https://github.com/AlibabaDamo888/today-logo-design
for: Today (todayai.cn) local skill
category: design
what: "按资深品牌设计师的工作流设计标志：先定一个清晰概念，用几何网格画 SVG，过 16px/单色/反白/货架测试，再做光学修正与交付。"
use_when:
  - "要设计或重做 logo、wordmark、monogram、图标"
  - "要 logo 概念方向与设计简报"
  - "要检查一个 SVG 标志是否够干净、能否缩小"
not_for:
  - "整套品牌 VI 手册排版"
  - "网页/海报整体视觉（用 huashu-design 等）"
triggers:
  - "设计个 logo"
  - "想个标志"
  - "品牌图形"
  - "monogram"
  - "wordmark"
  - "logo 审核"
skill_path: ~/.today/skills/user/logo-design/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-logo-design.git ~/.today/skills/user/logo-design
commands:
  - "python3 scripts/svg_audit.py logo.svg（审 SVG 标志）"
  - "python3 scripts/concept_sheet.py --help"
input: "品牌名、行业、调性、偏好（或现有 logo 的 SVG）"
output: "设计简报 + 若干概念方向 + 几何 SVG 标志 + 审计结论与变体"
runtime: "Python 3（纯标准库 + 可选 Pillow）"
upstream: https://github.com/kaankiziltug/logo-design-skill
upstream_stars: "10,131"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill)（2026-12-28：10,131 ★ · MIT）。

上游带一个 1,400+ 真实标志的可搜索库（`assets/library`，约 14 MB 的第三方商标 SVG）和检索脚本 `search_library.py`，本仓库**两者都没搬**（商标作品与体积原因），其余脚本与参考资料齐全。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-logo-design.git ~/.today/skills/user/logo-design
```

装好后说「给一个手工皮具工作室想 3 个 logo 方向」，会先写设计简报，再出 SVG 与审计。画完后跑 `scripts/svg_audit.py` 自检。

## 实测（2026-12-28，Today Linux 沙箱）

`python3 scripts/svg_audit.py /tmp/chart.svg` 可跑：对 Kami 生成的 bar 图 SVG 报 5 色、4 条观测、FAIL[live-text]、WARN[many-colors]、score 64/100。`search_library.py` 已随库删除。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/
scripts/
  build_catalog.py
  concept_sheet.py
  export_variants.py
  presentation_board.py
  preview_sheet.py
  render_png.py
  svg_audit.py
  svglib.py
templates/
  brand-guidelines-template.md
  presentation-spec.example.json
```

## 致谢

- 上游：[kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill)

## 许可证

MIT，见 `LICENSE`。
