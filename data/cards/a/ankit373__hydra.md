# ankit373/hydra

⭐ 13 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ankit373/hydra) · [官网](https://hydra.uvansa.com/) · 个人维护

**开发者的本地模型路由与答案校验控制平面**

Hydra 是一个终端 CLI（hyctl）与桌面应用形式的 AI 路由控制平面：自动发现本机的 API、本地模型服务器与 CLI agent，按各任务类型的历史通过记录与成本排序分发请求，并提供答案校验机制（ground 逐句溯源、JSON Schema、标签集匹配、模型一致度），失败时回退到更强的模型。每次请求记录 token 与估算成本，支持预算调节。以预编译二进制分发，支持 macOS/Linux/Windows 六个目标，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动发现 API key、本地模型服务器与 CLI agent，无需配置
- 按任务类型（writing/summary/extraction 等 9 类）的实测记录路由
- --check 支持 ground 溯源、JSON Schema、标签匹配等校验并可升级重试
- 每次请求记录 token 与估算成本，预算自动降档

## 适用场景

- 用低成本模型起草/抽取，自动校验后不达标再升级到更强模型
- 对摘要做逐句溯源检查，拦截数字/日期不在原文中的内容
- 本地模型上做工单分类，数据不出机器
- 统计各模型花费与通过率并设置预算降档

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L29: You probably have several models to hand: hosted APIs (OpenAI, Anthropic, Gemini, Bedrock, Mistral and others), loc
> L158: **Routing.** Hydra finds your models in about two seconds and sends each request to the lowest-cost one measured g

## 星数曲线

```mermaid
xychart-beta
    title "ankit373/hydra 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-26", "2027-01-01"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-03 12 → 2027-01-01 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `aa461323caac` · [字段定义](../../DATASET.md)*
