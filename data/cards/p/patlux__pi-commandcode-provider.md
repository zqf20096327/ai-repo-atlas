# patlux/pi-commandcode-provider

⭐ 217 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/patlux/pi-commandcode-provider) · [官网](https://pi.dev/packages/pi-commandcode-provider) · 个人维护

**为 pi/OMP 接入 Command Code Provider API 的自定义模型提供方扩展**

pi 编码代理的社区维护自定义 provider，将 Command Code Provider API 的 18 个模型接入 pi 与 Oh My Pi 主机：通过 /login 浏览器登录或粘贴 API key 认证，支持环境变量与多种 auth 文件格式读取凭据。按模型目录的 supported_endpoints 自动映射 Anthropic Messages、OpenAI Responses 或 Chat Completions 三种线路，支持 /commandcode-endpoint 持久化路由覆盖、模型目录缓存与离线启动、配额查询、状态与诊断命令。需要带 Provider API 权益的付费账户，Go 计划不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 Command Code Provider API 的 18 个模型到 pi/OMP 主机
- 按 supported_endpoints 自动选择 Messages/Responses/Chat Completions 线路，支持持久化路由覆盖
- 模型目录缓存与后台刷新，离线时沿用缓存启动
- /commandcode-quota、/commandcode-status、/commandcode-diagnostics 配额与诊断命令

## 适用场景

- 在 pi/Oh My Pi 中通过订阅方式使用 Command Code 的多模型
- 为不同模型固定或重置推理线路（chat-completions/responses/auto）
- 排查 Provider API 的 403 权益拒绝、401 认证失败与请求诊断

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: A custom provider for pi that connects to the Command Code Provider API.
> L99: Open `/model` and select one of the models provided by Command Code. Model availability changes over time and is re
> L105: The Provider API serves models on different wires, and `/provider/v1/models` advertises the routes each model answ

## 星数曲线

```mermaid
xychart-beta
    title "patlux/pi-commandcode-provider 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07"]
    y-axis "stars" 208 --> 219
    line [209, 216, 218, 217, 216, 214, 215, 216, 217]
```

2026-11-07 209 → 2026-12-07 217（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4a318663bf7c` · [字段定义](../../DATASET.md)*
