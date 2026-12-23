# loupistai/loupist

⭐ 203 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/loupistai/loupist) · [官网](https://loupist.com) · 组织维护

**面向投资者的本地优先 AI 投研桌面应用**

本地优先的桌面投资研究应用，将带引用的研究、K线图、自选股与组合集中在一个工作区，跨聊天与投资 bot 共享。核心机制：开启 Knowledge 后 AI agent 将核验过的事实与数据写入 World 知识图谱与 Lens Markdown wiki，配 0-LLM 精确小数数值检查；支持在原生图表上作画供 agent 读取、Chart Script 自定义指标语言、本地脚本采集与券商/交易所 Open API 及自定义 MCP 接入、定时自动化。使用用户已有的 AI CLI agent 订阅，数据留在本机、无遥测，不提供投资建议与自动执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- World 图谱存储可验证事实与带逐字节来源引用的数据
- Lens Obsidian 风格 wiki + 0-LLM 精确小数检查（零 token）
- AI 读取用户图表绘制并编写 Chart Script 自定义指标与信号
- 本地脚本采集、券商/交易所 Open API 与自定义 MCP 接入

## 适用场景

- 把带出处的财报研究与自选股集中在一个本地工作区管理
- 让 agent 持续积累供应链知识图谱并核验来源
- 为券商账户写本地只读脚本跟踪持仓与估值
- 设置每日开盘前的行情与财报监控简报

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3:  The local-first AI Investment OS.
> L43: Turn on **Knowledge** in chat and your AI agent stops starting from zero. As it reads earnings calls, filings, tran
> L139: Loupist is local-first. Your workspaces, World graph, Lens wiki, scripts, and API credentials stay on your compute

## 星数曲线

```mermaid
xychart-beta
    title "loupistai/loupist 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 222
    line [4, 6, 8, 9, 67, 78, 82, 83, 85, 114, 121, 122, 133, 141, 144, 145, 196, 203]
```

2026-11-25 4 → 2026-12-23 203（+199）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `40bddafa310a` · [字段定义](../../DATASET.md)*
