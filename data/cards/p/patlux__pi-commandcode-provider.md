# patlux/pi-commandcode-provider

⭐ 223 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/patlux/pi-commandcode-provider) · [官网](https://pi.dev/packages/pi-commandcode-provider) · 个人维护

**为 pi 提供接入 Command Code API 的自定义模型 provider 扩展**

pi 与 Oh My Pi 的社区维护扩展包，通过 npm 安装后将 Command Code Provider API 的 18 个模型（含 Claude、GPT、DeepSeek、Kimi、GLM、MiniMax、Qwen）注册进宿主的 /model 选择器。机制包括浏览器登录或 API key 认证、多格式凭据文件读取、按 supported_endpoints 字段自动匹配 Anthropic Messages / OpenAI Responses / Chat Completions 三种线路、持久化端点覆盖命令、模型目录本地缓存与后台刷新，以及 /commandcode-status 等诊断命令。要求账户具备 Provider API 权限，Go 套餐不可用。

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

- 支持 pi install npm 与 Oh My Pi 插件两种安装路径
- 按模型自动路由 Anthropic Messages / Responses / Chat Completions 三种线路
- 模型目录缓存于本地，启动不等待网络，断网时使用缓存
- 提供 /commandcode-refresh、/commandcode-status、/commandcode-endpoint 等运行时命令

## 适用场景

- 在 pi 编码代理中使用 Command Code 订阅内的模型
- 为不同模型固定或切换推理线路
- 离线或目录接口不可用时依靠缓存继续加载模型列表

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: A custom provider for pi that connects to the Command Code Provider API.
> L25: pi install npm:pi-commandcode-provider
> L99: Open `/model` and select one of the models provided by Command Code. Model availability changes over time and is re

## 星数曲线

```mermaid
xychart-beta
    title "patlux/pi-commandcode-provider 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24"]
    y-axis "stars" 213 --> 225
    line [216, 214, 215, 216, 217, 218, 222, 221, 222, 223, 224, 223]
```

2026-11-25 216 → 2026-12-24 223（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `00e081d78709` · [字段定义](../../DATASET.md)*
