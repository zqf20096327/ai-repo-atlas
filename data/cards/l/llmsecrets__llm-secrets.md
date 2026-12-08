# llmsecrets/llm-secrets

⭐ 32 · Rust · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/llmsecrets/llm-secrets) · [官网](https://llmsecrets.com) · 组织维护

**防 AI 编码助手读取 .env 密钥的加密保管库工具**

面向使用 AI 编码助手的开发者：将密钥存入 AES-256-GCM 加密保管库，AI 在命令中只写占位符，真实值在隔离子进程运行时注入并在返回模型前清除。密钥由硬件认证器经 WebAuthn PRF 扩展派生，支持 YubiKey、Trezor、手机 passkey（caBLE）等；daemon 为 Rust 实现，客户端为 bash，活跃代码位于 scrt4/ 目录，AGPL-3.0 许可，提供源码构建与校验安装脚本两种途径。旧版 PowerShell/Electron/WSL 栈已归档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- $env[NAME] 占位符注入 + 子进程 stdout 清洗，模型上下文不接触明文
- WebAuthn PRF/hmac-secret 硬件绑定密钥，支持 YubiKey/Trezor/手机 passkey
- verify-self 二进制自校验与可复现的小体积源码审计路径
- 跨平台 daemon：macOS/Linux/Windows/WSL 同一构建

## 适用场景

- 让 Claude Code/Cursor 等代理执行含密钥命令而不泄露明文
- 团队为 .env 中的 API key 与数据库密码建立硬件绑定的本地保管
- 主网合约部署、生产推送等敏感操作交给 AI 自动化时保护凭证

## 场景标签

 · 领域:开发者工具/安全

## 证据(README 行号)

> L3: > **Protect your `.env` secrets from AI coding assistants.** Claude, Cursor, and other agents can *use* your secrets
> L123: LLM Secrets holds your secrets in an encrypted vault. The AI writes commands with placeholder names; the values ar

## 星数曲线

```mermaid
xychart-beta
    title "llmsecrets/llm-secrets 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-12", "2026-11-19", "2026-11-21", "2026-12-08"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32, 32]
```

2026-11-08 29 → 2026-12-08 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `000d28990c86` · [字段定义](../../DATASET.md)*
