# chenxiachan/textfold

⭐ 1,689 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/chenxiachan/textfold) · [官网](https://chenxiachan.github.io/textfold/) · 个人维护 · 中文 README

**把论文/网页/文件/AI 回复折叠成五级细节的本地阅读器**

一个在本机运行的阅读工具：粘贴链接（arXiv、PubMed Central、bioRxiv、Wikipedia、GitHub 等）或拖入 PDF/Office/EPUB 等文件，由模型把每个段落折叠为五级细节（全文→摘句→要点→主线→标题地图），逐级缩放并可回到作者原文；支持给 Claude Code/Pi 的 agent 回复折叠、选段提问并链接到出处、逐句翻译、高亮笔记、14 天有效期的分享链接。提供 macOS/Windows 安装包与 Python 包（localhost:3017），需连接一个已有模型（CLI、订阅计划或 API key），无账号。可选安装约 3.4 GB 的 MinerU PDF 引擎以更完整读取扫描件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五级细节折叠（全文/摘句/要点/主线/地图），每段可回溯原文
- 浏览器扩展一键抓取 Chrome/Edge/Brave 当前页，支持分享链接（14 天过期）
- 接入已有模型：Claude Code、ChatGPT 计划、OpenRouter 或多家 API key/Ollama
- 选段提问带出处链接，逐句翻译，高亮笔记随缩放保留

## 适用场景

- 阅读长论文时按需选择细节层级，降低认知负担
- 折叠 agent 每次回复，只看关键句
- 结合 Zotero/Obsidian 管理文献阅读流
- 给他人发折叠阅读链接，对方无需安装

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5:  Fold it, instead of summarizing it. AI decides what each level leaves out. Every paragraph opens back to the author
> L111: **Download the app** for macOS (Apple silicon or Intel) or Windows. Everything it needs is inside, Python included
> L149: TextFold uses a model you already have, and there is no account to create. It looks for one when it starts; if it 

## 星数曲线

```mermaid
xychart-beta
    title "chenxiachan/textfold 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 887 --> 1753
    line [959, 984, 1004, 1025, 1037, 1046, 1070, 1199, 1239, 1266, 1280, 1300, 1310, 1318, 1328, 1498, 1542, 1570, 1597, 1618, 1633, 1648, 1660, 1670, 1674, 1681, 1681]
```

2026-11-08 959 → 2026-12-08 1,681（+722）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `434c23062cc8` · [字段定义](../../DATASET.md)*
