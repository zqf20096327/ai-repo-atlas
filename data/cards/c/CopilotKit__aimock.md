# CopilotKit/aimock

⭐ 1,063 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/CopilotKit/aimock) · [官网](http://aimock.copilotkit.dev/) · 组织维护

**为 AI 应用测试提供本地确定性 mock 的服务器**

面向开发者的 AI 应用测试基础设施：以 npm 包形式提供 LLMock、MCPMock、A2AMock、AGUIMock、VectorMock 及搜索/rerank/moderation 等服务端 mock，全部跑在一个本地端口上，无需真实 API key 与网络。支持 11 个 provider 的 22 个 API 表面（OpenAI、Claude、Gemini、Bedrock、Azure、Vertex、Ollama、Cohere、OpenRouter、BytePlus Ark、ElevenLabs），覆盖流式、多模态与 Realtime 接口；提供录制/回放、混沌注入（错误/断流/限流/延迟）、模型异常行为模拟、请求日志与漂移检测。MIT 许可。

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

- 11 个 provider、22 个 API 表面的确定性 mock，单包单端口零依赖
- 录制真实 API 为 fixture 后离线回放，含 token 用量与计时信息
- 混沌测试与模型异常行为模拟（schema 违规、429、断流等）
- MCP 工具 fakes 脚本化、录制与伪造报告

## 适用场景

- 为 AI 应用的单元测试与端到端测试提供无网络的确定性 LLM 响应
- 录制真实 API 流量后在 CI 中离线回放做漂移测试
- 模拟限流、超时、畸形响应等故障场景验证客户端健壮性
- 为 MCP 客户端测试伪造工具应答并校验覆盖情况

## 场景标签

 · 领域:开发测试工具/LLM 基础设施

## 证据(README 行号)

> L3: **Mock infrastructure for AI application testing — point your SDK at one local port and every provider, protocol, an
> L50: aimock mocks everything your AI app talks to:
> L61: Run them all on one port with `npx @copilotkit/aimock --config aimock.json`, or use the programmatic API to compose

## 星数曲线

```mermaid
xychart-beta
    title "CopilotKit/aimock 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 1028 --> 1066
    line [1031, 1032, 1034, 1035, 1036, 1039, 1040, 1042, 1043, 1044, 1046, 1047, 1048, 1049, 1050, 1053, 1054, 1059, 1060, 1063, 1063]
```

2026-11-24 1,031 → 2026-12-23 1,063（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `afdb24b5b03f` · [字段定义](../../DATASET.md)*
