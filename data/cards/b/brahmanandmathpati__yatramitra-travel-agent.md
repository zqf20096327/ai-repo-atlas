# brahmanandmathpati/yatramitra-travel-agent

⭐ 3 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/brahmanandmathpati/yatramitra-travel-agent) · [官网](https://yatramitra-travel-agent-1.onrender.com) · 个人维护

**预算内规划行程、人工批准后才预订的 AI 旅行 Agent**

基于 FastAPI + LangChain/LangGraph 的旅行规划 Web 应用：用户输入出发地、目的地、日期与预算，Agent 通过工具调用查询航班/火车/酒店/天气并生成行程方案；代码层核验模型输出的 id、价格与总额，预订步骤要求人工批准并带幂等键防重复。全部数据由脚本生成的合成数据（15 城、10,710 航班、150 酒店）。无 GROQ_API_KEY 时回退到确定性的脚本替身模型；本地需 Python 3.10+，git clone 后 pip 安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代码层核验模型输出：id、价格、总额重算，不可行时如实说明
- 预订需人工批准，幂等键防止重复预订
- 无 API key 时运行确定性脚本替身，非真实 LLM
- 全部行程与价格为合成数据，不做真实预订

## 适用场景

- 在预算内比较印度城市间的航班、火车与酒店方案
- 学习带人工批准与代码校验的 agent 构建模式
- 通过 /api/plan 接口以 JSON 请求行程规划

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: ### Tell it where, when and how much. It plans the trip, checks its own maths, and books only after you say yes.
> L93: |No `GROQ_API_KEY`|An offline **scripted stand-in**: ordinary Python that behaves like a careful model. It is **not
> L123: git clone https://github.com/brahmanandmathpati/yatramitra-travel-agent.git

## 星数曲线

```mermaid
xychart-beta
    title "brahmanandmathpati/yatramitra-travel-agent 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `37d34de41ac5` · [字段定义](../../DATASET.md)*
