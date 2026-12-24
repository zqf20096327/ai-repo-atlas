# nullsink/nullsink

⭐ 12 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/nullsink/nullsink) · [官网](https://nullsink.is/) · 组织维护

**无账户加密货币付费的模型 API 计量代理服务**

预付费接入 AI 模型 API 的代理服务，不要求注册账户，声明不记录 IP 与请求日志。兼容 Anthropic Messages API 与 OpenAI Chat Completions/Responses 两种接口格式，用户将客户端 Base URL 指向该服务即可使用；支持 Claude Code、Open WebUI 等客户端接入。付费方式为 Monero、Bitcoin 与 Bitcoin Lightning（beta）。以 AGPL-3.0-or-later 许可发布，源码仓库托管于 GitHub。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需账户的预付费模型 API 接入，声明不记录 IP 与请求日志
- 提供 Anthropic Messages API 与 OpenAI 兼容两种端点格式
- 支持 Monero、Bitcoin、Bitcoin Lightning 加密货币付款
- 接入方包括 Claude Code、Hermes、OpenClaw、Pi、Open WebUI

## 适用场景

- 不想注册模型服务账户时以匿名方式调用 Anthropic/OpenAI 模型
- 用加密货币为 API 使用量预付费
- 将现有 OpenAI/Anthropic 客户端切换 Base URL 接入

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Prepaid access to AI model APIs with no account required.
> L12: |Integration|Base URL|

## 星数曲线

```mermaid
xychart-beta
    title "nullsink/nullsink 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-23 12 → 2026-12-24 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d6874d93610d` · [字段定义](../../DATASET.md)*
