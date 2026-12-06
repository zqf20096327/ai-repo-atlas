# lioensky/VCPToolBox

⭐ 2,472 · JavaScript · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/lioensky/VCPToolBox) · [官网](https://www.vcptoolbox.com) · 个人维护 · 中文 README

**部署在 LLM API 与前端之间的 Agent 运行时与记忆/插件中间层**

VCP 是位于 AI 模型 API 与前端应用之间的中间层运行时，通过统一指令协议、多层时间尺度持久化记忆（Rust 引擎 VexusMemo 与 RiverMemo）、分布式插件系统、统一工具回执与审计记录，以及多 Agent 群聊/协作框架，为接入的客户端（原生应用群、Codex/Zed 等支持自定义 Base URL 的第三方客户端）提供共享的记忆场与工具调用能力。Node.js 实现，支持 Docker 部署；许可证为 CC BY-NC-SA 4.0（非商业），并警示不要使用非官方中转 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多层时间尺度记忆体系（OneRing/VCPTimeLine/RiverMemo/TDB）
- 原生 Function Calling 零侵入桥接，改出口 URL 即接入工具与审计
- MCP 桥与独立记忆 HTTP API 供外部 Agent 直接读写记忆
- 双轨安检层对 CLI/代码修改等高危操作强制参数白名单校验

## 适用场景

- 为多个前端与 IDE Agent 提供统一的持久化记忆和工具调用后端
- 搭建多 Agent 群聊与跨端任务交接的协作环境
- 以 Node.js/Docker 自建带审计回执的 Agent 运行时服务

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L15: **VCP 2.0 是一套多维一体的工业级 Agent 运行时与全生态协同中枢，也是一片基于黎曼双曲几何的终极 AI 背景信息场。**
> L76: * **原生 FC 零侵入桥接（FunctionToolBrigeFuzzy）**：面向 Codex、Zed、OpenCode 等支持原生 Function Calling 且可自定义后端地址的客户端，VCP 仅注入单一空字段 `

## 星数曲线

```mermaid
xychart-beta
    title "lioensky/VCPToolBox 星数(近 23 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 2392 --> 2479
    line [2399, 2435, 2442, 2445, 2446, 2448, 2449, 2448, 2449, 2453, 2450, 2452, 2454, 2455, 2456, 2457, 2460, 2462, 2465, 2467, 2469, 2470, 2472]
```

2026-11-06 2,399 → 2026-12-06 2,472（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `62e488d709c9` · [字段定义](../../DATASET.md)*
