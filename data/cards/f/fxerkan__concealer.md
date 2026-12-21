# fxerkan/concealer

⭐ 18 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/fxerkan/concealer) · [官网](https://fxerkan.github.io/concealer/) · 个人维护

**本地优先的 AI 时代密钥管理器，让 AI 代理用密钥而不见密钥**

本地运行的密钥管理工具，提供 CLI、Web UI、TUI、MCP 服务器、Chrome 扩展与移动端接口。不自研加密，全部加密委托给 sops/age：保管库为 SOPS 加密的 YAML 文件，age 私钥不落盘、由主密码/恢复码/unlock token 包裹。每条密钥带 tenant/project/environment/repo 四维作用域并按最具体匹配继承；所有访问写入 HMAC 链式、防篡改的审计日志。MCP 服务器可让 AI 代理按名称列出并在命令环境注入密钥，明文值从代理上下文中遮蔽。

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

- 基于 sops/age 的本地加密保管库，无云、无遥测、无账户
- MCP 服务器让 AI 代理注入密钥而明文不出现在其上下文
- HMAC 链式审计日志支持完整性验证与 CSV/JSON 导出
- tenant/project/environment/repo 作用域与最具体匹配继承

## 适用场景

- 给 Claude Code 等 AI 编码代理提供密钥而不暴露明文
- 多项目间统一管理 API key、数据库凭据等凭据
- 在 git 中提交加密保管库并携带到其他机器解密

## 场景标签

 · 领域:开发者工具/安全

## 证据(README 行号)

> L11: > **The local-only AI Secret Manager for the AI-coding era.**
> L20: `concealer` is a thin, auditable wrapper around two battle‑tested tools — it does **not** implement its own cryptog
> L206: ### MCP (AI agents) — `concealer mcp` - `cer mcp`

## 星数曲线

```mermaid
xychart-beta
    title "fxerkan/concealer 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-06", "2026-12-21"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-22 16 → 2026-12-21 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1dad5049928e` · [字段定义](../../DATASET.md)*
