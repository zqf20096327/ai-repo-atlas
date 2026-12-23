# chenxiachan/textfold

⭐ 1,747 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/chenxiachan/textfold) · [官网](https://chenxiachan.github.io/textfold/) · 个人维护 · 中文 README

**把论文/网页/文件按五级细节折叠阅读的本地工具**

TextFold 把论文、网页、PDF、Office 文档与 AI 回复折叠为五个细节层级：1-2 级保留作者原文，3-5 级由模型生成段落要点、章节主线与主题地图，可逐级缩放回到原文。支持粘贴 arXiv/PMC/bioRxiv 等链接、拖入多种文件格式，提供 macOS/Windows 桌面应用与 Python 包，通过 Claude Code、ChatGPT 套餐、OpenRouter 或各家 API key 连接模型，无账号要求；带划词笔记、逐句翻译、链接分享（14 天过期）与浏览器扩展捕获功能。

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

- 段落级五层折叠，1-2 级为作者原文逐字保留
- 读取 arXiv/PMC/bioRxiv/medRxiv 链接与 PDF/Word/EPUB 等多格式文件
- 复用已有模型：Claude Code/ChatGPT 套餐/OpenRouter/API key/Ollama
- 浏览器扩展一键捕获页面，支持划词提问与逐句翻译

## 适用场景

- 分层阅读长论文，从主题地图缩放到原文
- 折叠自己 agent 的冗长回复，按键逐级展开
- 划词向 AI 提问并保留高亮笔记
- 生成链接把带笔记的文本分享给他人

## 场景标签

`科研工具` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5:  Fold it, instead of summarizing it. AI decides what each level leaves out. Every paragraph opens back to the author
> L29: ||Level|Each paragraph becomes|In whose words|
> L120: Open `http://localhost:3017`. The first time, connect a model; then paste a link or drop a file, and pick a langua

## 星数曲线

```mermaid
xychart-beta
    title "chenxiachan/textfold 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1276 --> 1789
    line [1318, 1328, 1498, 1542, 1570, 1597, 1618, 1633, 1648, 1660, 1670, 1674, 1681, 1689, 1701, 1704, 1709, 1714, 1715, 1719, 1724, 1732, 1736, 1739, 1741, 1744, 1747]
```

2026-11-24 1,318 → 2026-12-23 1,747（+429）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `fcd90473b662` · [字段定义](../../DATASET.md)*
