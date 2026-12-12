# CopilotKit/aimock

⭐ 1,047 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/CopilotKit/aimock) · [官网](http://aimock.copilotkit.dev/) · 组织维护

**为 AI 应用测试提供本地确定性 mock 服务的工具**

aimock 是面向 AI 应用测试的本地 mock 基础设施：将 SDK 指向一个本地端口即可获得确定性的模拟响应。覆盖 LLM API（OpenAI/Claude/Gemini/Ollama 等 11 个 provider 的 22 个 API 面）、MCP 工具、A2A agent 协议、AG-UI 事件流、向量数据库、搜索、rerank 与内容审核接口。核心机制包括录制真实 API 后离线回放的 record & replay、支持 TTFT/tps/jitter 配置的流式时序模拟、混沌测试（500/429/断流）与请求日志。以 npm 包分发，提供 Docker 镜像与 Helm chart，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个包、一个端口 mock LLM API、MCP、A2A、AG-UI、向量库与搜索，无外部依赖
- Record & Replay：代理真实 API 保存为 fixture 后可确定性离线回放，请求变更会被标记为 stale
- 混沌测试与模型异常行为注入（500 错误、429 限流、schema 违规、拒答、断流）
- 提供请求日志、Prometheus 指标、Vitest/Jest 插件与 Docker + Helm 部署

## 适用场景

- 为 AI 应用编写无网络、无 API key 的确定性单元测试与 e2e 测试
- 录制真实 provider 响应后在 CI 中离线回放
- 用混沌注入测试应用的限流、断流与错误处理路径
- 测试 MCP 工具调用与 agent 协议交互

## 场景标签

 · 领域:AI 应用测试基础设施

## 证据(README 行号)

> L3: **Mock infrastructure for AI application testing — point your SDK at one local port and every provider, protocol, an
> L14: One package, one port, zero dependencies. LLM APIs, image generation and
> L35: aimock mocks everything your AI app talks to:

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7bb77ab0db14` · [字段定义](../../DATASET.md)*
