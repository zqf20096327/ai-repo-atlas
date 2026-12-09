# CopilotKit/aimock

⭐ 1,044 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/CopilotKit/aimock) · [官网](http://aimock.copilotkit.dev/) · 组织维护

**AI 应用测试的本地 mock 基础设施：一个端口模拟各类 LLM API 与服务**

面向 AI 应用测试的 mock 服务器：将开发中的 SDK 指向一个本地端口，即可确定性应答 LLM API、图像/语音/视频生成、MCP 工具、A2A agent、AG-UI 事件流、向量数据库、搜索与 rerank 等接口，无需 API key 与外网。支持录制真实 API 生成 fixture 并离线重放（含时序与 token 用量）、混沌注入（错误/断流/限流）、模型异常行为模拟、请求日志与 Prometheus 指标。以 npm 包分发，提供 CLI、编程式 API、Docker/Helm 部署与 Vitest/Jest 插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个包一个端口模拟 11 家 provider 共 22 个 API 面，零依赖
- Record & Replay：录制真实 API 为 fixture 离线确定性重放，变更的重放标记为 stale
- 混沌测试与模型异常行为模拟（错误、断流、429、schema 违规等）
- Docker + Helm 镜像用于 CI/CD，Vitest/Jest 零配置插件

## 适用场景

- AI 应用端到端测试中替代真实 LLM API 调用
- 用混沌注入测试应用对限流、断流与错误响应的处理
- 录制真实 API 流量后在 CI 中离线重放回归测试
- 模拟 MCP/A2A/AG-UI 协议调试 agent 应用

## 场景标签

 · 领域:AI 开发工具/测试

## 证据(README 行号)

> L3: **Mock infrastructure for AI application testing — point your SDK at one local port and every provider, protocol, an
> L46: Run them all on one port with `npx @copilotkit/aimock --config aimock.json`, or use the programmatic API to compose

## 星数曲线

```mermaid
xychart-beta
    title "CopilotKit/aimock 星数(近 21 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 1006 --> 1047
    line [1009, 1010, 1012, 1013, 1014, 1015, 1018, 1021, 1025, 1028, 1031, 1032, 1034, 1035, 1036, 1039, 1040, 1042, 1043, 1044, 1044]
```

2026-11-10 1,009 → 2026-12-09 1,044（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e9e98c83fef7` · [字段定义](../../DATASET.md)*
