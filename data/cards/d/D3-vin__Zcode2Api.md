# D3-vin/Zcode2Api

⭐ 62 · Go · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/D3-vin/Zcode2Api) · [官网](https://t.me/D3_vin) · 个人维护

**把 Z.AI Zcode 订阅转成 OpenAI/Anthropic 兼容 API 的代理**

用 Go 编写的单二进制代理服务，面向持有 Z.AI Zcode Start Plan 订阅的用户，将账号额度以 OpenAI Chat 与 Anthropic Messages 两种协议对外提供。核心机制：JWT 账号池轮转与配额耗尽自动切换、429/负载错误时自动换出口 IP 重试、内嵌 Node.js 模块处理阿里云验证码、SQLite 存储且无外部服务依赖。带 Web 仪表盘管理账号配额、代理分组与密钥。运行需 Node.js 在 PATH；上游模型目录从账号计费同步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制同时提供 `/v1/chat/completions` 与 `/v1/messages` 双协议端点
- JWT 账号池轮转，配额耗尽/429/负载错误自动故障转移
- 仪表盘管理账号状态、代理 sticky/rotate 分组与实时监控
- 内嵌 Node.js 模块处理阿里云验证码，SQLite 零外部依赖

## 适用场景

- 在 Cursor、OpenCode 等兼容 OpenAI 协议的客户端里接入 Z.AI 模型
- 在 Claude Code 中以 Anthropic 协议调用 Zcode 账号
- 多账号场景下自动轮转配额并监控使用量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: OpenAI & Anthropic-compatible proxy for Z.AI (ZCode Start Plan) with JWT account pool, automatic failover, captcha h
> L20: - 🔓 **Dual Protocol** — Anthropic Messages (`/v1/messages`) + OpenAI Chat (`/v1/chat/completions`)
> L21: - 🧩 **Account Pool** — JWT rotation with automatic failover on quota exhaustion

## 星数曲线

```mermaid
xychart-beta
    title "D3-vin/Zcode2Api 星数(近 18 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 26 --> 65
    line [31, 32, 33, 43, 40, 29, 50, 51, 52, 53, 54, 55, 57, 58, 59, 60, 62, 62]
```

2026-10-29 31 → 2026-12-01 62（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c688d2870251` · [字段定义](../../DATASET.md)*
