# EasyMetaAu/helm-api

⭐ 36 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/EasyMetaAu/helm-api) · 组织维护 · 中文 README

**自托管 LLM 网关：用配置为多模型流量做路由与回退**

以 Node/TypeScript（Hono 框架）实现的自托管网关，把多个订阅账号、API key 与中转（如 OpenRouter）汇到一个端点后。请求按 config/*.yaml 驱动：先分类，再按 lane 选择主模型与有序回退链，配额耗尽或限流时自动切换下一个模型；支持 OpenAI Chat/Responses、Anthropic Messages、Gemini 四种协议进出互译，含流式与工具调用。每个请求记录完整路由轨迹、成本与延迟；提供管理控制台、按 key 的限流/预算/记忆、订阅账号池与熔断。README 提示经网关路由订阅可能违反供应商条款，属自愿选项。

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

- lane + 有序回退链：限流/故障自动切换模型，客户端不见错误
- 四种协议（OpenAI Chat/Responses、Anthropic Messages、Gemini）互译
- 订阅账号池：按 5 小时/7 天配额窗口比较选号，熔断与冷却
- 请求级决策轨迹记录，管理控制台与 key 持有者门户

## 适用场景

- 多个 agent 客户端共用一套 key 与订阅，统一入口
- 供应商限流时自动切到备用模型保持可用
- 团队内分发带预算与限流的 key 并查看各自用量

## 场景标签

`模型网关` `LLM 可观测性` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L25: Every tool keeps its own model list, its own keys and its own fallback habits. A subscription works in one app and 
> L29: - **Use any client.** OpenAI Chat, Anthropic Messages, OpenAI Responses and Google Gemini in, any upstream out, str

## 星数曲线

```mermaid
xychart-beta
    title "EasyMetaAu/helm-api 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 31 --> 37
    line [32, 33, 34, 35, 36, 36]
```

2026-12-04 32 → 2027-01-02 36（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `32c2accdf3b6` · [字段定义](../../DATASET.md)*
