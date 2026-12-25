# chenxiachan/textfold

⭐ 1,755 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/chenxiachan/textfold) · [官网](https://chenxiachan.github.io/textfold/) · 个人维护

**把论文/网页/文件折叠成五级细读度的本地阅读工具**

本机运行的阅读应用：粘贴链接（arXiv、PubMed Central、bioRxiv、维基百科、GitHub 等）或拖入 PDF/Office/EPUB 等文件，由模型把每段文字折叠为五级细读度（原文/摘要句/要点/主线/主题地图），逐级缩放并可回到原文；支持段落高亮笔记、逐句翻译、按段落提问、浏览器扩展一键抓取当前页面、链接分享（14 天过期）以及折叠 Claude Code/Pi 的 agent 回复。桌面应用含 Python，或以 Python 包/源码运行；需连接一个已有模型。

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

- 段落级五层折叠，逐级缩放并回到原文词句
- 读取 arXiv/PMC/bioRxiv/medRxiv、PDF、Office、EPUB 等多类来源
- 浏览器扩展（Chrome/Edge/Brave）一键抓取当前页面
- 复用已有模型：本地 CLI、ChatGPT 计划、OpenRouter 或 API key

## 适用场景

- 分层阅读长论文，先看主题地图再逐级深入
- 把 agent 的长回复按层级快速浏览
- 逐句翻译外文论文并对照原文 PDF 阅读

## 场景标签

`科研工具` `文档问答` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5:  Fold it, instead of summarizing it. AI decides what each level leaves out. Every paragraph opens back to the author
> L35: |**5**|**Topic**|a few words; the text becomes a map of section cards|AI|
> L120: Open `http://localhost:3017`. The first time, connect a model; then paste a link or drop a file, and pick a langua

## 星数曲线

```mermaid
xychart-beta
    title "chenxiachan/textfold 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1473 --> 1780
    line [1498, 1542, 1570, 1597, 1618, 1633, 1648, 1660, 1670, 1674, 1681, 1689, 1701, 1704, 1709, 1714, 1715, 1719, 1724, 1732, 1736, 1739, 1741, 1744, 1747, 1749, 1755]
```

2026-11-26 1,498 → 2026-12-25 1,755（+257）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b8179501314f` · [字段定义](../../DATASET.md)*
