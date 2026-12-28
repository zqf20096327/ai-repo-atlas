# loupistai/loupist

⭐ 208 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/loupistai/loupist) · [官网](https://loupist.com) · 组织维护

**给个人投资者的本地优先 AI 投研工作台**

macOS/Windows 桌面应用，将带引用的研究、图表、观察清单与投资机器人整合在同一工作区。核心机制：接入用户已有的 CLI AI 代理（Codex/Claude/Gemini/Grok/OpenCode），把核验过的事实写入本地 World 知识图谱、把分析写入 Obsidian 风格的 Lens wiki，并附带 0-LLM 精确小数检查；代理还可在应用内编写图表脚本、采集脚本与定时任务。数据本地存储、零遥测，不提供投资建议。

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

- World 本地知识图谱：带逐字节来源引用的可核验事实与关系
- Lens Markdown wiki + 0-LLM 精确小数检查（无幻觉、无 token 成本）
- AI 代理读取图表手绘内容并生成自定义指标与信号脚本
- 本地定时自动化与投资机器人，脚本改动经 SHA-256 校验后需人工确认

## 适用场景

- 跨对话积累带引用的公司研究与供应链图谱
- 用自有券商 Open API 同步只读持仓到本地组合
- 定时生成早盘观察清单与财报/申报文件简报
- 在 K 线图上画线并让 AI 生成突破信号脚本

## 场景标签

`知识图谱` `金融量化` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L3:  The local-first AI Investment OS.
> L28: Use your existing AI provider, including OpenAI Codex, Claude, Gemini, Grok or OpenCode. Loupist requires no separa
> L41: Turn on **Knowledge** in chat and your AI agent stops starting from zero. As it reads earnings calls, filings, tran

## 星数曲线

```mermaid
xychart-beta
    title "loupistai/loupist 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28"]
    y-axis "stars" 0 --> 227
    line [9, 67, 78, 82, 83, 85, 114, 121, 122, 133, 141, 144, 145, 196, 203, 205, 208, 208]
```

2026-11-29 9 → 2026-12-28 208（+199）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cb9f85807079` · [字段定义](../../DATASET.md)*
