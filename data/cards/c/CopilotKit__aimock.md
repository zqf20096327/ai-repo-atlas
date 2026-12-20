# CopilotKit/aimock

⭐ 1,060 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/CopilotKit/aimock) · [官网](http://aimock.copilotkit.dev/) · 组织维护

**AI 应用测试的本地 mock 服务器：模拟 LLM API、MCP、A2A 等协议**

npm 包形式的 AI 应用测试基础设施：将 SDK 指向一个本地端口即可获得确定性的模拟响应，覆盖 LLM 对话/Responses/Realtime、图像生成、TTS、转录、视频生成、嵌入、MCP 工具、A2A agent、AG-UI 事件流、向量数据库、搜索、rerank 与审核端点，无需 API key 与网络。提供 Record & Replay（录制真实 API 为 fixtures 后离线重放）、混沌测试（错误/断流/限速）、请求日志、OpenAPI 路由目录与流式时序控制。MIT 许可，零依赖。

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

- 一个包一个端口模拟 LLM API、MCP、A2A、AG-UI、向量库与搜索等服务
- Record & Replay：代理录制真实 API 为 fixtures，确定性重放并标记过期片段
- 混沌测试：500 错误、畸形 JSON、中途断流、429 限速与延迟注入
- 请求日志、OpenAPI 路由目录与按 X-Test-Id 隔离的运行时控制

## 适用场景

- AI 应用端到端测试中离线模拟 LLM 与 agent 协议响应
- 录制真实 API 后在 CI 中确定性重放并检测漂移
- 测试应用的取消、断流、限速与模型异常行为路径

## 场景标签

 · 领域:开发工具/AI 应用测试

## 证据(README 行号)

> L3: **Mock infrastructure for AI application testing — point your SDK at one local port and every provider, protocol, an
> L35: aimock mocks everything your AI app talks to:

## 星数曲线

```mermaid
xychart-beta
    title "CopilotKit/aimock 星数(近 21 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1025 --> 1063
    line [1028, 1031, 1032, 1034, 1035, 1036, 1039, 1040, 1042, 1043, 1044, 1046, 1047, 1048, 1049, 1050, 1053, 1054, 1059, 1060, 1060]
```

2026-11-21 1,028 → 2026-12-20 1,060（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `22e80e36d44f` · [字段定义](../../DATASET.md)*
