# cypherstead/self-improving-ai-tools

⭐ 116 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/cypherstead/self-improving-ai-tools) · 个人维护

**从用户纠正中自我改进的日常 AI 工作区，回执可链上封存**

Grove 是一个开源工作区，覆盖 scam 检测、信件解读、回复撰写、文档问答等 11 种日常 AI 工具，另有 Assistant 可调用本地工具、文档、网页与 MCP 服务器。核心机制为 Evolve：用户一次纠正被转为 lesson，工具指令被重写，新版本须在未见过的 lesson 上胜过旧版才会保留，且每个版本可读可回滚。被接受的回答生成加盐回执，可通过 Merkle 批次封存到 Robinhood Chain 并用独立 Rust 校验器核验。需自备 Claude API key（存于浏览器），本地以 Node.js 单进程运行。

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

- 纠正驱动的学习循环：新版须通过未见 lesson 的考试才上线，版本可读可撤销
- 盐化回执 + Merkle 批次封存至 Robinhood Chain，无主且无资金合约
- 独立 Rust 校验器从引擎分离，可自行核验回执与合约代码
- Assistant 集成本地工具、文档、网页与 MCP 服务器，改动前先询问

## 适用场景

- 让日常 AI 工具在多次纠正后保留改进版本
- 对接受的 AI 回答生成可公开核验的回执
- 基于自有文件做带精确出处的问答

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L9: Grove is an open source workspace for everyday AI jobs: checking a message for scams, explaining a letter, writing a
> L15: - **Evolve.** Learns from corrections, with an exam before any new version goes live. Every version can be read and
> L19: - **Your own key.** The Claude API key stays in the browser and is never written to the database.

## 星数曲线

```mermaid
xychart-beta
    title "cypherstead/self-improving-ai-tools 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 115 --> 117
    line [116, 116]
```

2026-12-30 116 → 2027-01-02 116（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2656d08c52a9` · [字段定义](../../DATASET.md)*
