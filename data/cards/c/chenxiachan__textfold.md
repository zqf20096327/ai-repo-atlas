# chenxiachan/textfold

⭐ 1,701 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/chenxiachan/textfold) · [官网](https://chenxiachan.github.io/textfold/) · 个人维护 · 中文 README

**把论文/网页/文件/AI回复折叠成5级细节的阅读器**

本地运行的文档阅读器，将论文、网页和文件折叠为五个细节层级（全文、关键句、要点、结论、主题地图），每级可展开回到作者原文。读取 arXiv/PubMed Central/bioRxiv 等链接及 PDF/Word/EPUB 等文件，支持逐句翻译、批注高亮、思维导图、链接分享（14 天过期）与浏览器扩展抓取页面。复用本机已有的模型（Claude Code、ChatGPT 计划等）或 API key 生成层级与回答，通过 `textfold get` 命令可向 agent 按层交付文档。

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

- 五级折叠：每段从全文到主题词逐级缩放，短层级保留作者原文
- 读取 arXiv/PMC/bioRxiv/medRxiv/维基百科/GitHub 及 PDF、Office、EPUB 等多种来源
- 复用本机已有模型或任意 OpenAI 兼容端点，无需注册账号
- 链接分享（14 天）与浏览器扩展一键抓取当前页面

## 适用场景

- 分层阅读长论文，从章节地图逐级下钻到原文
- 折叠 Claude Code/Pi 等 agent 的冗长回复
- 逐句翻译外文文献并保留公式排版
- 把文献库接入 Zotero/Obsidian 工作流

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L33: |**3**|**Key**|its point and the reason for it|AI, resting on the Brief sentences|
> L63: 1. **Install TextFold 0.10.40 or later** (download) and open it. It connects itself to Chrome, Edge, Brave and Chro
> L120: Open `http://localhost:3017`. The first time, connect a model; then paste a link or drop a file, and pick a langua

## 星数曲线

```mermaid
xychart-beta
    title "chenxiachan/textfold 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 958 --> 1768
    line [1025, 1037, 1046, 1070, 1199, 1239, 1266, 1280, 1300, 1310, 1318, 1328, 1498, 1542, 1570, 1597, 1618, 1633, 1648, 1660, 1670, 1674, 1681, 1689, 1701, 1701]
```

2026-11-12 1,025 → 2026-12-11 1,701（+676）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `d15b6fbd9ce8` · [字段定义](../../DATASET.md)*
