# patlux/pi-commandcode-provider

⭐ 216 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/patlux/pi-commandcode-provider) · [官网](https://pi.dev/packages/pi-commandcode-provider) · 个人维护

**pi 的 Command Code API 自定义 provider 扩展，接入 18 个模型**

面向 pi 编码代理与 Oh My Pi 的社区维护非官方 provider 扩展，通过 Command Code Provider API 提供 Claude、DeepSeek、Kimi、GLM、Qwen 等 18 个模型。按 npm 包安装后经 /login 以浏览器登录或 API key 认证；按模型的 supported_endpoints 自动路由到 Anthropic Messages、OpenAI Responses 或 Chat Completions 三种线协议，支持持久化端点覆盖、模型目录缓存与离线加载、配额查询与诊断报告。要求具备 Provider API 权限的付费计划，Go 计划不含 API 访问。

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

- 按 supported_endpoints 自动映射三种线协议（Messages/Responses/Chat Completions）
- 模型目录缓存与后台刷新，离线时使用上次成功目录
- /commandcode-endpoint 持久化端点覆盖与 /commandcode-diagnostics 诊断报告
- 支持 pi 与 Oh My Pi 双宿主，凭据从多个 auth 文件按序读取

## 适用场景

- 在 pi 或 OMP 中通过一个订阅接入 Command Code 的多个模型
- 为不同模型指定或恢复端点线协议
- 排查 API 权限、模型访问与传输状态问题

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: A custom provider for pi that connects to the Command Code Provider API.
> L8: > **Disclaimer:** This is an unofficial, community-maintained integration. It is not affiliated with, endorsed by, o
> L12: This extension requires Provider API access. GOAT, Pro, Max, Team and Provider accounts with API entitlement use th

## 星数曲线

```mermaid
xychart-beta
    title "patlux/pi-commandcode-provider 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05"]
    y-axis "stars" 208 --> 219
    line [213, 209, 216, 218, 217, 216, 214, 215, 216, 216]
```

2026-11-02 213 → 2026-12-05 216（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0ae4fcd549af` · [字段定义](../../DATASET.md)*
