# 卫生监督法规标准库（供 AI 检索）

一套面向 AI 的中文卫生监督法规 / 标准语料库：**965 篇、约 1246 万字**，
内容均为已公开发布的法律法规、部门规章、规范性文件与国家标准 / 行业标准文本。

> 来源：从 IMA「卫生监督（浙江省裁量）」知识库镜像而来；扫描件经 OCR / 视觉转录补齐。
> 整理时间：2026-12-24。**仅供检索参考，不构成法律意见；正式引用请以官方发布原件为准。**
> 更新方式：维护者在 IMA 更新后运行同步脚本，本仓库自动重建并推送（README / INDEX / corpus 每次重新生成）。

## 其他入口（原始来源）

- **语雀「卫生监督」公开知识库**：<https://www.yuque.com/fangboqiang/dgf0xt> —— 在线浏览版（1152 篇，含本库之外的目录节点；网页为动态渲染，AI 直接抓取不如本仓库方便，适合人看）
- **腾讯 ima 知识库「卫生监督（浙江省裁量）」**：IMA 客户端 / 小程序内查看（官网 <https://ima.qq.com>）—— 本库的镜像来源；如需在 IMA 里打开，可在 IMA 里搜索该知识库名，或向维护者要分享链接

> 说明：本仓库是给 AI 用的纯文本镜像；上述两个入口是原始/在线版本，内容可能比快照更新，**时效以它们为准**。

## 这是什么

- 卫生监督执法常用的法律、行政法规、部门规章、规范性文件、标准（GB / GBZ / WS / CJ 等）与浙江地方文件
- 覆盖：医疗卫生、传染病防治、职业卫生、放射卫生、消毒、饮用水、公共卫生、学校卫生、血液、计生等
- 每篇一份 Markdown，带元数据头（来源、文件夹、同步时间、是否 OCR）
- 全库可全文检索；附目录、分类合订本与 JSONL 语料

## 目录结构

```
README.md            本文件
INDEX.md             全库目录（965 篇：标题 · 标准号 · 类型 · 字数 · 路径）
llms.txt             给 AI 的入口说明
index.json           结构化目录（JSON）
library/             逐篇 Markdown 原文（按分类分文件夹）
  <分类>/<标题>.md
  _manifest.json     文字层抽取的 889 篇：media_id → 文件 / 字数 / 同步时间
  _ocr_manifest.json 63 篇 Windows OCR
  _vision_manifest.json 13 篇视觉转录
corpus/
  <分类>.md          分类合订本（把该分类所有篇目拼成一个 md）
  corpus.jsonl       每行一篇：{id,title,category,path,std,engine,chars,text} —— 可直接做 RAG / 向量化
```

## 文本质量分级（引用必读）

| 类型 | 数量 | 说明 |
|---|---|---|
| text | 889 | 原 PDF 有文字层，直接抽取；最可靠 |
| ocr | 63 | 扫描件经 Windows OCR；有同音/形近字错误，**比较符（≥/≤）可能丢失**，表格会被拍平 |
| vision | 13 | 扫描件经视觉模型逐页转录（GB 38456、GB/T 5750 系列、GB/T 36876、GB/T 42392）；表格较准，生僻专名仍可能错 |

- 文首元数据里的 `ocr=win-zh-Hans` / `ocr=model-vision` 可区分；无此标记即文字层原文本
- 正文中 `<!-- page N -->` 为扫描件 PDF 页码，可回原件核对
- 全库有约 52 条 `<!-- 原件如此：… -->` 注释：**原标准自身印错、缺字或前后矛盾之处，均照原文录入并加注，未擅改**
- **凡涉及数字、限值、浓度、剂量、比较关系：必须以官方 PDF 原件为准**

## 给 AI / 使用者的建议

1. 先读 `INDEX.md` 定位；要引用就打开 `library/` 下对应文件，出处写成 `library/<分类>/<文件>.md`
2. 做检索/向量化：用 `corpus/corpus.jsonl`（每行一篇，字段含 `text`）
3. 想要"一个文件读完一类"：用 `corpus/<分类>.md`
4. 时效：本库是 2026-12-23 的快照；是否现行有效请查官方来源（国家法律法规数据库 flk.npc.gov.cn、卫健委 nhc.gov.cn、国家标准全文公开系统 openstd.samr.gov.cn 等）

## 已知缺口（如实说明）

- 13 篇视觉转录为模型读图录入，未逐字人工校对；64 篇 OCR 未经人工逐字校对
- 少量标准原件本身存在排印错误（已用"原件如此"注释标出），不要当作本库转录错误
- 个别文件附件/附录为图（色谱图、示意图），已保留图题与图注文字，图形内容未转写

## 相关项目

- [whthomas/china-laws](https://github.com/whthomas/china-laws) — 每日从国家法律法规数据库同步的 3.2 万+ 部法律法规（Markdown + YAML frontmatter，带时效性状态），查通用法规去这里
- [lttxzmj/chinese-law-corpus](https://github.com/lttxzmj/chinese-law-corpus) — 1513 部法律 / 司法解释 / 行政法规的逐条结构化 JSON（已迁移到 Gitee）
- [dengcao/Chinese-Laws](https://github.com/dengcao/Chinese-Laws) — 面向 RAG 的逐条法律文本数据集
- [PKU-YuanGroup/ChatLaw](https://github.com/PKU-YuanGroup/ChatLaw)、[pengxiao-song/LaWGPT](https://github.com/pengxiao-song/LaWGPT) — 中文法律大模型

本库专注卫生监督这一垂直领域（卫生标准 GB / GBZ / WS、地方裁量基准、执法文书规范等），与上面的通用法规库互补。

## 版权与使用

- 法规、标准文本的著作权归原发布机关所有；本仓库仅作公开文本的汇编与检索整理
- 整理格式、索引与脚本部分以 CC BY 4.0 提供
