# CopilotKit/aimock

⭐ 1,063 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/CopilotKit/aimock) · [官网](http://aimock.copilotkit.dev/) · 组织维护

**给 AI 应用测试用的本地 mock 服务器：一个包模拟全部依赖服务**

面向 AI 应用开发者与测试工程师的 Node.js mock 基础设施：将 SDK 指向一个本地端口即可确定性应答 LLM API（OpenAI/Claude/Gemini 等 11 家 22 个 API 面）、MCP 工具、A2A/AG-UI 协议、向量数据库、搜索与 rerank。支持从真实 API 录制并回放 fixture、多轮对话匹配、注入 500/429/断流等故障的混沌测试、请求日志与 OpenAPI 路由目录。可编程 API 或 CLI 运行，也可挂载到已有 HTTP 服务器；Bedrock 需额外的 NodeHttpHandler。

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

- 11 家 provider、22 个 API 面的确定性 mock，含流式支持
- Record & Replay：代理真实 API 录制 fixture，可复现 TTFT 与逐帧节奏
- 混沌测试：500/429/断流/延迟注入，支持 seed 复现
- MCP 场景假件、工具磁带与 fake 报告，未用的 fake 可使测试失败

## 适用场景

- 无密钥、无网络地端到端测试调用 LLM API 的应用
- 录制一次真实 API 响应，在 CI 中永久确定性回放
- 模拟限流、断流等异常，验证应用的容错逻辑
- 离线回放录制的 MCP 服务器测试 agent 流程

## 场景标签

 · 领域:AI 应用测试/开发工具

## 证据(README 行号)

> L3: **Mock infrastructure for AI application testing — point your SDK at one local port and every provider, protocol, an
> L50: aimock mocks everything your AI app talks to:
> L61: Run them all on one port with `npx @copilotkit/aimock --config aimock.json`, or use the programmatic API to compose

## 星数曲线

```mermaid
xychart-beta
    title "CopilotKit/aimock 星数(近 21 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 1028 --> 1066
    line [1031, 1032, 1034, 1035, 1036, 1039, 1040, 1042, 1043, 1044, 1046, 1047, 1048, 1049, 1050, 1053, 1054, 1059, 1060, 1063, 1063]
```

2026-11-23 1,031 → 2026-12-22 1,063（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f93dbb4a2b5d` · [字段定义](../../DATASET.md)*
