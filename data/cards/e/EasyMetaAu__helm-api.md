# EasyMetaAu/helm-api

⭐ 33 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/EasyMetaAu/helm-api) · 组织维护

**自托管 LLM 路由网关：用配置而非代码管理流量**

开源（MIT）自托管 LLM 路由网关，用 Hono/TypeScript 构建，管理面板为 SvelteKit。应用以 OpenAI/Anthropic/Gemini 协议发送请求，仅需改 base_url 与 key；网关分类请求、按 lane（economy/balanced/premium 及 coding/json/vision 等任务 lane）选择模型与账户，上游故障时按有序链回退，必要时翻译协议，并记录完整决策轨迹。支持 OAuth 订阅（Claude Pro/Max、ChatGPT Codex、GitHub Copilot 等）作为后端池、按 key 的限额与预算、内存中间件、请求级审计与重放。提供浏览器引导安装向导与管理台。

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

- 多协议文本与图像路由：OpenAI Chat/Responses、Anthropic Messages、Gemini，支持流式与故障转移
- 三层请求分类：确定性规则（默认开启）→ 可选小模型评估 → default_lane 兜底
- OAuth 订阅账号池作为后端：Claude Pro/Max、ChatGPT Codex、GitHub Copilot、实验性 SuperGrok
- 每请求红acted 决策记录、payload 检查器与 Retry 重放；七语言管理台与自助门户

## 适用场景

- 多个 LLM 应用统一接入网关，改配置切换模型而客户端不动
- 把订阅账号池化为后端并按 key 限额与预算控制成本
- 排查为什么某请求被路由到某上游并重放调试

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L20: Helm API puts that work in one place: an open-source, self-hosted **LLM routing gateway** — *nginx for the LLM worl
> L95: |🛣️|**Lanes + policies**|Requests route through lanes (`economy`, `balanced`, `premium`, plus task lanes like `codi
> L98: |🔐|**OAuth subscriptions**|Route Claude Pro/Max, ChatGPT Codex, GitHub Copilot, and experimental xAI/SuperGrok subs

## 星数曲线

```mermaid
xychart-beta
    title "EasyMetaAu/helm-api 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-12-13", "2026-12-18"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-19 31 → 2026-12-18 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `71cdc13f9aaa` · [字段定义](../../DATASET.md)*
