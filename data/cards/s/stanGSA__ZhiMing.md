# stanGSA/ZhiMing

⭐ 303 · Python · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/stanGSA/ZhiMing) · [官网](https://zhiming.mom) · 个人维护 · 中文 README

**多 Agent 命理咨询应用与 MCP 服务器，排盘事实逐项可核验**

从零手写的 Python 多 Agent Harness（不含 LangChain/LangGraph），围绕塔罗、六爻、西方占星、八字、五格、解梦、每日运势七个确定性插件运行。所有天文经度、宫位、干支、牌面均由确定性代码计算，LLM 仅做综合解读，回答中每条事实与 ref_id 由代码逐项校验，不匹配即拒绝重写。支持 single/multi 两种执行模式，可作为 MCP Server 接入 Claude Desktop，提供 CLI、本地 Web UI 与在线演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性排盘 + 逐项事实校验，幻觉回答被代码拒绝并重写
- multi 模式：编排器并行调度最多 5 个隔离领域专家，代码合并跨系统共振/张力
- MCP stdio 服务器暴露 10 个确定性计算工具，服务内零 LLM 调用
- 危机表达即时中止并展示地区匹配的求助热线，禁止健康/法律/投资等确定性预测

## 适用场景

- 通过 Claude Desktop 调用八字、占星、塔罗等确定性排盘工具
- 本地部署无 API key 的离线命理演示沙箱
- 作为 Agent 工程基准测试事实接地与叙事综合能力

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: **ZhiMing** is a **framework-free LLM agent harness** written from scratch in Python (no LangChain, no LangGraph), 
> L21: **Every symbolic fact—ephemeris longitudes, house cusps, solar terms, stems/branches, and drawn cards—is computed b
> L63: ## Use as an MCP Server (Claude Desktop)

## 星数曲线

```mermaid
xychart-beta
    title "stanGSA/ZhiMing 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 82 --> 319
    line [101, 105, 107, 108, 111, 151, 176, 188, 190, 193, 202, 206, 207, 225, 239, 242, 258, 282, 293, 300, 300]
```

2026-12-04 101 → 2027-01-02 300（+199）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `993805128cfc` · [字段定义](../../DATASET.md)*
