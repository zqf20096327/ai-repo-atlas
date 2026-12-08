# CopilotKit/aimock

⭐ 1,044 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/CopilotKit/aimock) · [官网](http://aimock.copilotkit.dev/) · 组织维护

**AI 应用测试的本地 mock 基础设施：一个端口模拟全部依赖**

面向 AI 应用与 agent 测试的 mock 服务器套件：将 SDK 指向本地端口即可确定性响应其依赖的服务，覆盖多家 LLM API（含流式与 WebSocket）、图像/语音/视频生成、转写、embeddings、MCP、A2A、AG-UI、向量数据库、搜索、rerank 与 moderation。支持录制真实 API 并离线回放、混沌注入（500/429/断流）、请求日志、Prometheus 指标，并提供 Vitest/Jest 插件、Docker 镜像与 Helm chart 供 CI 使用。MIT 许可，npm 安装，零依赖。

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

- 一个包、一个端口模拟 LLM/MCP/A2A/AG-UI/向量库/搜索等多类服务
- 录制真实 API 为 fixture 并确定性回放，可检出已变更的过期录制
- 混沌测试与模型异常行为模拟（错误参数、schema 违规、refusals 等）
- 请求日志、OpenAPI 路由目录、Prometheus 指标与 Vitest/Jest 插件

## 适用场景

- 在 CI 中离线运行依赖 LLM API 的端到端测试
- 模拟限流、超时、畸形响应等故障路径
- 为 agent 工具链录制 MCP 工具响应并离线回放
- 测试按 token 计费的钱包逻辑（回放真实用量帧）

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Mock infrastructure for AI application testing — point your SDK at one local port and every provider, protocol, an
> L35: aimock mocks everything your AI app talks to:
> L46: Run them all on one port with `npx @copilotkit/aimock --config aimock.json`, or use the programmatic API to compose

## 星数曲线

```mermaid
xychart-beta
    title "CopilotKit/aimock 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1005 --> 1047
    line [1008, 1009, 1010, 1012, 1013, 1014, 1015, 1018, 1021, 1025, 1028, 1031, 1032, 1034, 1035, 1036, 1039, 1040, 1042, 1043, 1044, 1044]
```

2026-11-08 1,008 → 2026-12-08 1,044（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `eeb86327658e` · [字段定义](../../DATASET.md)*
