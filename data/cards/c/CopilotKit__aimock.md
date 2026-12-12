# CopilotKit/aimock

⭐ 1,048 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/CopilotKit/aimock) · [官网](http://aimock.copilotkit.dev/) · 组织维护

**为 AI 应用测试提供本地 mock 服务器：模拟 LLM API、MCP、向量库等**

面向 AI 应用开发与测试团队的基础设施工具：将 SDK 指向一个本地端口后，以确定性方式模拟应用所依赖的各类服务，包括多家 LLM API、图像/语音/视频生成、转录、嵌入、MCP 工具、A2A agent、AG-UI 事件流、向量数据库、搜索与 rerank 等接口。支持录制真实 API 生成 fixture 并离线回放，提供混沌测试（错误、断流、限流）、请求日志、漂移检测与 Prometheus 指标。以 npm 包分发，零依赖，可用 CLI 或编程 API 组合使用。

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

- 单包单端口模拟 LLM、MCP、A2A、AG-UI、向量库、搜索等多类服务，无需密钥与网络
- 录制真实 API 为 fixture 并确定性回放，含 token 用量与成本数据
- 混沌测试：500 错误、畸形 JSON、断流、429 限流与延迟注入
- 请求日志、OpenAPI 路由目录与 Prometheus 指标

## 适用场景

- 本地离线跑 AI 应用的端到端测试，不产生真实 API 账单
- 测试 agent 在工具报错、限流、断流等异常路径下的行为
- 通过录制回放做回归测试与漂移检测

## 场景标签

 · 领域:AI 应用测试/开发工具

## 证据(README 行号)

> L3: **Mock infrastructure for AI application testing — point your SDK at one local port and every provider, protocol, an
> L14: One package, one port, zero dependencies. LLM APIs, image generation and
> L35: aimock mocks everything your AI app talks to:
> L46: Run them all on one port with `npx @copilotkit/aimock --config aimock.json`, or use the programmatic API to compose

## 星数曲线

```mermaid
xychart-beta
    title "CopilotKit/aimock 星数(近 19 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1010 --> 1050
    line [1013, 1014, 1015, 1018, 1021, 1025, 1028, 1031, 1032, 1034, 1035, 1036, 1039, 1040, 1042, 1043, 1044, 1046, 1047]
```

2026-11-13 1,013 → 2026-12-12 1,047（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `5d03db7219bd` · [字段定义](../../DATASET.md)*
