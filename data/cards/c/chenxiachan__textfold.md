# chenxiachan/textfold

⭐ 1,681 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/chenxiachan/textfold) · [官网](https://chenxiachan.github.io/textfold/) · 个人维护 · 中文 README

**面向读者与研究者：把论文/网页/文件折叠为五级细节阅读**

TextFold 是本地运行的阅读工具：粘贴链接（arXiv、PubMed Central、bioRxiv、Wikipedia、GitHub 等）或拖入 PDF、Office、EPUB 等文件，由 AI 将每个段落折叠为五个细节级别（全文→关键句→要点→主线→主题地图），可逐级缩放回到原文，支持段落定位对照 PDF 原页、划线笔记随级别缩放、逐句翻译、提问并链接到出处段落，以及 Zotero/Obsidian/浏览器扩展集成。模型连接复用本地已有的 Claude Code、Codex、ChatGPT 订阅或 API key。应用可下载安装包，或以 Python 包运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 段落级五级折叠（Full/Brief/Key/Takeaway/Topic），每级可回到作者原文
- 浏览器扩展一键抓取当前页面（Chrome/Edge/Brave）
- 支持 Zotero 库读取、Obsidian 关联与折叠 agent 回复（Claude Code/Pi）
- 读取本地 PDF 与文档，可选 MinerU 引擎处理扫描件

## 适用场景

- 分级阅读 arXiv 论文，从概览逐级展开到全文
- 折叠 AI agent 的长回复，按键逐级缩放阅读
- 阅读网页文章时保留登录态和付费内容并折叠
- 把 Zotero 文献库接入本地阅读并回传批注

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L26: Choose the level of detail you need, and lower your cognitive load.
> L142: |An API key|**Settings › Add provider**: Anthropic, OpenAI, DeepSeek, Qwen, Zhipu GLM, Kimi, MiniMax, Google, Olla
> L11: Runs on your computer

## 星数曲线

```mermaid
xychart-beta
    title "chenxiachan/textfold 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 400 --> 1797
    line [516, 959, 984, 1004, 1025, 1037, 1046, 1070, 1199, 1239, 1266, 1280, 1300, 1310, 1318, 1328, 1498, 1542, 1570, 1597, 1618, 1633, 1648, 1660, 1670, 1674, 1681]
```

2026-11-07 516 → 2026-12-07 1,681（+1,165）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `59432894a3af` · [字段定义](../../DATASET.md)*
