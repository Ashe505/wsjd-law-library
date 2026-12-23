# 只有索引、没有正文的扫描件（0 份）

> 更新于 2026-12-07。**77 份扫描件已全部转成可检索正文**：
> 64 份用 Windows OCR（`ocr=win-zh-Hans`），13 份用视觉模型逐页转录（`ocr=model-vision`）。
> 本文件保留为“空清单”与流程备忘，不再有条目。

## 视觉转录怎么做（已验证 13 份）

1. 取件：`node work/_grab.cjs "<标题片段>" work/vision/<名字>.pdf`
2. 渲染：`work/_render_pages_v2.py <pdf> <outdir> <scale> <first> <last>`
   **不要用 `work/_render_all.py`**——这类 PDF 每页资源字典都登记了全部页图，`imgs[0]` 永远拿到封面。
3. 校验：渲染出的 PNG 必须 SHA256 互不相同，再分路 `read_image` 转录；每页写 `<!-- page N -->`，头部写 `ocr=model-vision confidence=high`。
4. 合并：`node tools/merge_vision_parts.cjs --parts "…" --pages N --folder … --title … --out …`，页标记不全自动拒写。

## 视觉转录专项经验（2026-12-07）

- 数字、化学式、上下标必须放大复核；**比较符（≥/≤）最容易丢**。
- 原件本身常有排印错（单位、缺字、前后矛盾），一律照抄并在页末加 `<!-- 原件如此：… -->`，不改原文。
- 多路并行时，合并后必须校验：页标记 1..N 无缺无重、跨段首尾句衔接。
