# patlux/pi-commandcode-provider

⭐ 222 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/patlux/pi-commandcode-provider) · [官网](https://pi.dev/packages/pi-commandcode-provider) · 个人维护

**为 pi 接入 Command Code Provider API 的自定义 provider 扩展**

面向 pi（及 Oh My Pi 插件）的社区维护扩展，将宿主接入 Command Code 的 Provider API，覆盖含 Claude、GPT、DeepSeek、Kimi、GLM、MiniMax、Qwen 在内的 18 个模型。支持 /login 浏览器登录或 API key、环境变量与多路径 auth 文件读取；按模型 supported_endpoints 自动选择 Anthropic Messages / OpenAI Responses / Chat Completions 三种 wire，并可用 /commandcode-endpoint 持久化覆盖。模型目录在线拉取并本地缓存，离线时沿用缓存。使用前提是账户具备 Provider API 权限，Go 计划不含 API 访问。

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

- 按模型 supported_endpoints 自动映射三种 wire（Messages/Responses/Chat Completions）
- 模型目录在线刷新并缓存，离线启动不阻塞宿主加载
- 支持浏览器登录、API key、环境变量与多个 auth 文件路径的凭据查找
- 提供 /commandcode-status 与 /commandcode-diagnostics 诊断命令

## 适用场景

- 在 pi 中通过订阅账户调用 Command Code 提供的多家模型
- 为不同模型固定或切换推理端点 wire
- 离线或网络不稳时使用缓存目录继续选择模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: A custom provider for pi that connects to the Command Code Provider API.
> L99: Open `/model` and select one of the models provided by Command Code. Model availability changes over time and is re

## 星数曲线

```mermaid
xychart-beta
    title "patlux/pi-commandcode-provider 星数(近 11 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 213 --> 223
    line [216, 218, 217, 216, 214, 215, 216, 217, 218, 222, 222]
```

2026-11-12 216 → 2026-12-11 222（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `7ce54978411d` · [字段定义](../../DATASET.md)*
