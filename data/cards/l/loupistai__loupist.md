# loupistai/loupist

⭐ 216 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/loupistai/loupist) · [官网](https://loupist.com) · 组织维护

**给个人投资者的本地优先 AI 投研工作台**

本地优先的桌面投研应用：围绕外部 CLI Agent（OpenAI Codex、Claude、Gemini、Grok、OpenCode）组织投资研究流程。核心机制包括 World 事实图谱（记录带逐字来源引用的可验证事实）、Lens Markdown 研究维基与 0-LLM 精确小数数值检查、Agent 在应用内编写图表脚本与 Python/Node 采集脚本（启动前经人工审查并校验 SHA-256）、券商/交易所 Open API 与自定义 MCP 接入，以及本地定时投资机器人。要求 macOS 13.4+ Apple Silicon 或 Windows x64，本地数据不出设备，不提供投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- World 图谱记录可验证事实并支持逐字来源引用核对
- Lens 维基内置 0-LLM 精确小数数值检查（Clear/Triggered）
- Agent 编写的采集脚本默认 stopped 草稿，SHA-256 校验防意外改动
- 支持 Obsidian/Markdown 文件夹作为本地工作区打开

## 适用场景

- 让 AI Agent 持续阅读财报与电话会并沉淀可溯源的事实图谱
- 用本地脚本桥接自己的券商 Open API 同步持仓
- 给自绘趋势线编写自定义指标与价格突破提醒
- 安排工作日早间行情与公告监控简报

## 场景标签

`知识图谱` `金融量化` · 领域:知识与检索

## 证据(README 行号)

> L3:  The local-first AI Investment OS.
> L27: Use your existing AI provider, including OpenAI Codex, Claude, Gemini, Grok or OpenCode. Loupist requires no separa
> L40: Turn on **Knowledge** in chat and your AI agent stops starting from zero. As it reads earnings calls, filings, tran

## 星数曲线

```mermaid
xychart-beta
    title "loupistai/loupist 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 65 --> 228
    line [78, 82, 83, 85, 114, 121, 122, 133, 141, 144, 145, 196, 203, 205, 208, 212, 214, 215, 215]
```

2026-12-04 78 → 2027-01-02 215（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e0637beeee5e` · [字段定义](../../DATASET.md)*
