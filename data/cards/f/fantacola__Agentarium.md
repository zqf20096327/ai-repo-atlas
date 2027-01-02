# fantacola/Agentarium

⭐ 3 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/fantacola/Agentarium) · 个人维护

**本地运行的多智能体实验平台：观察 AI 群体行为与决策**

基于 FastAPI、SQLite(WAL)、SSE 与原生 ES 模块 UI 构建的本地单用户实验室工具：多个对等 agent 通过公共看板、隔离私信、秘密简报与共享 Markdown 文档进行交互，支持 5 种执行模式、混合模型分队、token 稀缺经济、逐回合工作记忆 diff 检查与运行报告（实测指标/推导诊断/可选付费 LLM 解读）。无 API key 即可用内置展示运行与离线演示；可接入 Ollama/LM Studio 或 OpenRouter。无用户认证，不应暴露公网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 公共看板 + 服务端可见性校验的隔离私信与秘密简报
- 5 种执行模式与逐回合暂停、指定下一个 agent、注入消息的人机协作
- Token Survival 经济：预算扣除、转账托管、淘汰与 Gini 指标
- 内置 3 个英文展示运行、离线演示模式，运行可导出/导入 JSON

## 适用场景

- 在本地无 API key 环境复现预置的多 agent 群体决策场景
- 接入本地 Ollama/LM Studio 模型观察混合模型队伍的通信模式
- 用 fork 功能从任意回合分支实验并对比不同执行顺序
- 设置成本硬上限后在 OpenRouter 上运行付费实验

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: A **local-first multi-agent laboratory** for observing emergent behavior, cooperation, communication patterns, and c
> L7: **No API key required** — starts with **3 pre-loaded English showcase runs** plus a free offline demo mode, or conne
> L110: Agentarium is designed as a **local-first, single-user laboratory tool**. It has **no user authentication or multi

## 星数曲线

```mermaid
xychart-beta
    title "fantacola/Agentarium 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `cd4c88b54acd` · [字段定义](../../DATASET.md)*
