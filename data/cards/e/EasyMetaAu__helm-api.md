# EasyMetaAu/helm-api

⭐ 33 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/EasyMetaAu/helm-api) · 组织维护 · 中文 README

**自托管 LLM 网关：按配置路由多模型流量并记录每次请求**

以 Node/TypeScript + Hono 构建的自托管网关，把多个订阅账号、API 密钥与中继聚合到一个端点。请求经鉴权、分类、车道（lane）选择后按有序回退链执行，上游失败自动切换下一模型；支持 OpenAI Chat/Responses、Anthropic Messages、Gemini 四种协议进出互转，含流式与工具调用。每次请求保留完整路由记录、成本与延迟；按密钥提供限额、预算与项目级记忆。通过 Docker Compose 或 Node ≥22 + pnpm 10 从源码构建运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多种订阅（Claude/ChatGPT Codex/Copilot/SuperGrok）与密钥池化共享，含配额窗口与冷却机制
- 车道+有序回退链，客户端仅改 base_url 即接入
- 协议互转：OpenAI Chat/Responses、Anthropic Messages、Gemini 输入，任意上游输出
- 每请求完整决策记录，附管理控制台与密钥持有者门户

## 适用场景

- 在多个 Agent/客户端间共用同一批模型账号与配额
- 某个模型限流或故障时自动回退到备用模型
- 给团队成员分发带限额与预算的 API 密钥
- 审计每个请求走了哪条链路、花了多少钱

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L25: Every tool keeps its own model list, its own keys and its own fallback habits. A subscription works in one app and 
> L29: - **Use any client.** OpenAI Chat, Anthropic Messages, OpenAI Responses and Google Gemini in, any upstream out, str
> L75: Architecture: your apps send OpenAI, Anthropic, Responses or Gemini requests to the Helm gateway. A request passes 

## 星数曲线

```mermaid
xychart-beta
    title "EasyMetaAu/helm-api 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-13", "2026-12-24"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-25 32 → 2026-12-24 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `9a2b975a385b` · [字段定义](../../DATASET.md)*
