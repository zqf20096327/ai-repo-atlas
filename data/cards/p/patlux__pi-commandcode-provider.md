# patlux/pi-commandcode-provider

⭐ 215 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/patlux/pi-commandcode-provider) · [官网](https://pi.dev/packages/pi-commandcode-provider) · 个人维护

**为 pi 扩展接入 Command Code API 的自定义模型 provider**

pi 与 Oh My Pi 的社区维护扩展包，将 Command Code Provider API 接入为模型 provider：支持浏览器登录或 API key 认证、读取环境变量与多个已有 auth 文件、按模型 catalog 自动选择 Anthropic Messages/OpenAI Responses/Chat Completions 三种 wire，提供 /commandcode-refresh、/commandcode-status、/commandcode-diagnostics 等命令与离线 catalog 缓存。仅推理使用 Provider API；Go 计划无 API 访问权限，账户 entitlement 限制由上游决定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 pi 与 Oh My Pi 两种宿主，npm 包形式安装
- 按 catalog 的 supported_endpoints 自动映射三种 API wire，并支持持久化端点覆盖
- 多种凭据来源：浏览器登录、API key 粘贴、环境变量、三个 auth 文件路径
- 离线缓存 catalog 启动即注册，后台刷新；/commandcode-diagnostics 输出脱敏支持报告

## 适用场景

- 在 pi 中通过 Command Code 订阅使用 Claude、DeepSeek、GLM 等模型
- 在 Oh My Pi 中复用同一 provider 包与凭据
- 需要在端点层做模型路由诊断与支持的团队

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: A custom provider for pi that connects to the Command Code Provider API.
> L107: - Claude models answer on `/provider/v1/messages` only.

## 星数曲线

```mermaid
xychart-beta
    title "patlux/pi-commandcode-provider 星数(近 11 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 208 --> 219
    line [210, 212, 213, 209, 216, 218, 217, 216, 214, 215, 215]
```

2026-10-30 210 → 2026-12-02 215（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5bdf46e290fd` · [字段定义](../../DATASET.md)*
