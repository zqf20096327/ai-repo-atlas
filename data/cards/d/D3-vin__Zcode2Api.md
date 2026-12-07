# D3-vin/Zcode2Api

⭐ 65 · Go · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/D3-vin/Zcode2Api) · [官网](https://t.me/D3_vin) · 个人维护

**为 Z.AI（ZCode）账号提供 OpenAI/Anthropic 兼容代理的网关**

用 Go 编写的单二进制 API 代理，面向 Z.AI（ZCode Start Plan）账号：维护 JWT 账号池，在配额耗尽、429、负载错误（3012/3007/3009/3010/529）时自动切换账号并轮换代理出口；同时暴露 Anthropic Messages（/v1/messages）与 OpenAI Chat（/v1/chat/completions）两种协议。内嵌 Node.js 模块处理阿里云验证码，附带仪表盘查看账号配额、代理与状态，支持 OAuth 登录、批量/文件导入 JWT、JSON 备份导出导入。运行需 Node.js 在 PATH 上（验证码处理）；README 声明仅供教育与互操作用途，非 Z.AI 官方产品。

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

- 单二进制同时暴露 Anthropic 与 OpenAI 两种兼容协议
- JWT 账号池轮换与配额耗尽自动 failover
- 内嵌 Node.js 模块处理阿里云验证码
- 仪表盘实时监控账号配额、代理与状态

## 适用场景

- 让 Cursor、OpenCode 等 OpenAI 兼容客户端接入 Z.AI 账号
- 让 Claude Code 等 Anthropic 兼容客户端使用 GLM 模型
- 管理多账号配额轮换与代理出口

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: OpenAI & Anthropic-compatible proxy for Z.AI (ZCode Start Plan) with JWT account pool, automatic failover, captcha h
> L20: - 🔓 **Dual Protocol** — Anthropic Messages (`/v1/messages`) + OpenAI Chat (`/v1/chat/completions`)
> L21: - 🧩 **Account Pool** — JWT rotation with automatic failover on quota exhaustion

## 星数曲线

```mermaid
xychart-beta
    title "D3-vin/Zcode2Api 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 26 --> 68
    line [29, 50, 51, 52, 53, 54, 55, 57, 58, 59, 60, 62, 63, 64, 65, 65]
```

2026-11-07 29 → 2026-12-07 65（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `34e02c895e9f` · [字段定义](../../DATASET.md)*
