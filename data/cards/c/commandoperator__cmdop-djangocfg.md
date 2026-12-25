# commandoperator/cmdop-djangocfg

⭐ 23 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/commandoperator/cmdop-djangocfg) · [官网](https://djangocfg.cmdop.ai) · 组织维护

**一条命令启动 Django+Next.js SaaS 开发栈，供 AI agent 协同开发**

Django CFG 是可复用的 Python 库与 Docker 开发工作区，提供 Django API、Next.js 前端与账户中心、Storybook、PostgreSQL 及 OpenAPI 多语言客户端生成。内置账户/OTP/JWT、TOTP、邮件、健康检查、支付、分析等应用模块，配置基于 Pydantic 类型化模型。Docker 工作区运行在 Linux 开发服务器上，经 CMDOP 准入后 AI agent 可通过 MCP 或 SDK 在该检出中编辑代码并运行测试；仅用库时可完全脱离 Docker 与 CMDOP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 make docker-quickstart 启动 Django+Next.js+Storybook+PostgreSQL 工作区
- 从 DRF/OpenAPI 契约生成 TypeScript/Python/Go/Rust/Swift/Protobuf 客户端
- 内置账户、TOTP、邮件、支付、分析等开箱应用，经类型化配置开关
- 经 CMDOP 准入后 AI agent 通过 MCP/SDK 接入开发工作区

## 适用场景

- 快速初始化 SaaS 产品的后端与前端开发脚手架
- 让 AI agent 在远程服务器检出中代为修改代码并跑测试
- 从同一 API 契约为多端生成类型化客户端

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L31:  The library works without Docker, the reference app or CMDOP.
> L35: 1. **A container your AI can work in.** Quickstart starts the CMDOP workspace
> L39: 2. **A lean Django app.** Django CFG is a reusable Python library for validated

## 星数曲线

```mermaid
xychart-beta
    title "commandoperator/cmdop-djangocfg 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-25"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-02 23 → 2026-12-25 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `adab2ac4f28f` · [字段定义](../../DATASET.md)*
