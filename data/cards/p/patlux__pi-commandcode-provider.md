# patlux/pi-commandcode-provider

⭐ 223 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/patlux/pi-commandcode-provider) · [官网](https://pi.dev/packages/pi-commandcode-provider) · 个人维护

**为 pi/OMP 接入 Command Code API 的自定义 provider 扩展**

面向 pi 与 Oh My Pi 主机的社区维护扩展包，通过 npm 安装后将 Command Code Provider API 注册为模型提供方，覆盖 Claude、GPT、DeepSeek、Kimi、GLM、MiniMax、Qwen 等模型目录。机制包括：浏览器登录或 API key 认证、多凭据读取顺序（环境变量/auth 文件）、按模型 supported_endpoints 自动选择 Messages/Responses/Chat Completions 三种线协议、持久化端点覆盖与离线目录缓存。限制：需自备带 Provider API 权限的 Command Code 账户，Go 计划不含 API 访问，属于非官方集成。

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

- npm 一键安装，支持 pi 与 Oh My Pi 两种宿主
- 按模型目录自动路由 Anthropic Messages/Responses/Chat Completions 三种线协议
- 模型目录离线缓存，启动不等待网络
- /commandcode-status、/commandcode-refresh 等运行时诊断与刷新命令

## 适用场景

- 在 pi 中通过订阅账户使用 Command Code 托管的多个模型
- 为不同模型指定持久的端点/线协议覆盖
- 离线环境下用缓存目录继续启动 pi

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: A custom provider for pi that connects to the Command Code Provider API.
> L12: This extension requires Provider API access. GOAT, Pro, Max, Team and Provider accounts with API entitlement use th

## 星数曲线

```mermaid
xychart-beta
    title "patlux/pi-commandcode-provider 星数(近 14 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 213 --> 225
    line [216, 214, 215, 216, 217, 218, 222, 221, 222, 223, 224, 223, 224, 223]
```

2026-11-28 216 → 2026-12-27 223（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `609ebcd250f1` · [字段定义](../../DATASET.md)*
