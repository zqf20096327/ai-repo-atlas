# CopilotKit/aimock

⭐ 1,070 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/CopilotKit/aimock) · [官网](http://aimock.copilotkit.dev/) · 组织维护

**AI 应用测试的本地 mock 服务器：模拟 LLM API/MCP/向量库等服务**

面向 AI 应用开发者与测试者的 mock 基础设施：将 SDK 指向一个本地端口后，LLM API、图像/语音/视频生成、转录、embeddings、MCP 工具、A2A agent、AG-UI 事件流、向量数据库、搜索、rerank 与 moderation 均按 fixture 确定性应答，无需 API key 与外网。提供录制-回放（含时序与 token 用量还原）、多轮对话匹配、混沌注入（500/429/断流/延迟）、请求日志与 OpenAPI 路由目录。npm 安装，可作为库嵌入或经 CLI 在单端口运行全部服务，也支持挂载到已有 Node HTTP 服务器（该模式下 WebSocket 端点不可用）。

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

- 一个包、一个端口、零依赖，模拟 LLM API/MCP/A2A/AG-UI/向量库/搜索等服务
- 录制-回放：捕获逐帧时间戳与 token 用量/成本，回放确定性并可标记过期 fixture
- 混沌测试：500 错误、畸形 JSON、中断流、429 限流、延迟注入，可运行时调节
- MCP 场景伪造与工具磁带（Tool Tapes），按调用顺序离线回放工具应答

## 适用场景

- AI 应用的单元测试与端到端测试中替代真实 LLM/工具服务
- 从真实 API 录制 fixture 后离线回放，控制测试成本与确定性
- 注入 429/500/断流等故障，验证应用的容错路径
- 对 MCP agent 测试中每个工具的伪造应答做使用情况核查

## 场景标签

 · 领域:AI 开发/测试基础设施

## 证据(README 行号)

> L3: **Mock infrastructure for AI application testing — point your SDK at one local port and every provider, protocol, an
> L54: |**LLMock**|OpenAI (Chat/Responses/Realtime GA/GPT-Live), Claude, Gemini (REST/Live/Interactions/Embeddings), Bedro
> L61: Run them all on one port with `npx @copilotkit/aimock --config aimock.json`, or use the programmatic API to compose

## 星数曲线

```mermaid
xychart-beta
    title "CopilotKit/aimock 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1033 --> 1073
    line [1036, 1039, 1040, 1042, 1043, 1044, 1046, 1047, 1048, 1049, 1050, 1053, 1054, 1059, 1060, 1063, 1066, 1067, 1068, 1069, 1070, 1070]
```

2026-12-02 1,036 → 2026-12-31 1,070（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `85c293399047` · [字段定义](../../DATASET.md)*
