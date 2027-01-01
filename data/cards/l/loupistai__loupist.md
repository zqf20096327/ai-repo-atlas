# loupistai/loupist

⭐ 215 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/loupistai/loupist) · [官网](https://loupist.com) · 组织维护

**面向投资者的本地优先 AI 投资工作台**

macOS/Windows 桌面应用，围绕投资研究组织 AI agent 工作流：AI agent 在阅读财报、电话会议、PDF 等资料后将带逐字出处的事实写入本地图谱（World）与 Obsidian 风格 Markdown wiki（Lens），并可用确定性小数运算做 0-LLM 数值检查。支持在图表上绘制趋势线供 agent 读取、编写本地 Python/Node 数据采集脚本、接入券商 Open API 与自定义 MCP 服务器、调度定时投资简报。本地优先，无遥测，使用用户已有的 AI provider 订阅，无独立账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- World 事实图谱带逐字字节范围出处引用，可跨会话复用与导出
- Lens wiki 的 0-LLM 精确小数数值检查，零 token 成本
- agent 读取图表绘制内容并编写 Chart Script 自定义指标与信号
- 本地 Collectors 脚本经 SHA-256 校验后手动启动，券商实盘下单需人工批准

## 适用场景

- 整理带出处的个股研究与供应链图谱
- 让 agent 生成行情看板与模拟组合跟踪权重和盈亏
- 接入券商 Open API 做只读持仓同步
- 定时扫描持仓公告生成晨报

## 场景标签

`金融量化` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3:  The local-first AI Investment OS.
> L39: Turn on **Knowledge** in chat and your AI agent stops starting from zero. As it reads earnings calls, filings, tran
> L135: Loupist is local-first. Your workspaces, World graph, Lens wiki, scripts, and API credentials stay on your compute

## 星数曲线

```mermaid
xychart-beta
    title "loupistai/loupist 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 53 --> 229
    line [67, 78, 82, 83, 85, 114, 121, 122, 133, 141, 144, 145, 196, 203, 205, 208, 212, 214, 215]
```

2026-12-03 67 → 2027-01-01 215（+148）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `65c64439c142` · [字段定义](../../DATASET.md)*
