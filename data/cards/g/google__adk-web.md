# google/adk-web

⭐ 1,093 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/google/adk-web) · [官网](https://adk.dev) · 组织维护

**为 ADK agent 开发者提供的内置调试与开发 Web UI**

ADK Web 是随 Google Agent Development Kit 附带的开发者界面，用于 agent 的开发与调试，界面展示事件（Events）、追踪（Tracing）、工件（Artifacts）与评估（Evaluations）等模块。前端为 Angular 工程，通过 npm 安装依赖并启动开发服务器，后端通过 `adk web` 命令运行 Python/Java 版 google-adk，开发服务器将 API 调用代理到后端实现同源访问，可自定义前后端端口并指向远程后端。另提供 v2 分支的 Agent Command Center（2.0 alpha），由 Agents CLI 驱动。项目处于 Pre-GA 阶段，采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Events/Tracing/Artifacts/Evaluations 等调试界面
- dev server 将 API 调用代理到后端，浏览器侧同源
- 支持自定义前后端端口与远程后端（ADK_BACKEND）
- v2 分支提供基于 Agents CLI 的 Agent Command Center

## 适用场景

- 本地开发与调试 ADK agent 并查看事件与追踪
- 对 agent 运行结果做评估
- 连接远程工作机上运行的后端进行开发

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11:  Agent Development Kit Web is the built-in developer UI that integrated with Google Agent Development Kit for easie
> L19: Agent Development Kit (ADK) is a flexible and modular framework for developing and deploying AI agents. While optim
> L21: ADK web is the built-in dev UI that comes along with adk for easier development and debug.

## 星数曲线

```mermaid
xychart-beta
    title "google/adk-web 星数(近 17 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 1071 --> 1095
    line [1073, 1074, 1076, 1080, 1083, 1082, 1083, 1084, 1085, 1087, 1089, 1091, 1092, 1093, 1092, 1093, 1093]
```

2026-11-29 1,073 → 2026-12-28 1,093（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `18a1d9f9f9c4` · [字段定义](../../DATASET.md)*
