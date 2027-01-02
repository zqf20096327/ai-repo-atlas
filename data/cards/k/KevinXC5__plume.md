# KevinXC5/plume

⭐ 20 · Go · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/KevinXC5/plume) · [官网](https://kevinxc5.github.io/plume-site/) · 个人维护 · 中文 README

**面向个人用户的纯 Go 原生桌面邮件客户端，内置 AI 摘要**

基于 Go 与 MyGo、零 CGO 构建的 macOS/Windows 原生邮件客户端。核心机制包括 IMAP/SMTP 多账号统一管理（Gmail、Outlook OAuth2 PKCE、QQ、163 等及任意 IMAP/SMTP）、IMAP IDLE 实时推送与降级长连接、SQLite（WAL+FTS5）本地缓存与全文检索、AES-256-GCM 本地加密与 Ed25519 验签增量更新。AI 部分：内置多家模型 API 的摘要与快捷回复、验证码本地离线识别、可选默认关闭的本地 CLI 供 AI 自动化整理邮件（三档权限，不开放发信与删除）。安装包约 7.6-8.2 MB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账号统一管理，支持 OAuth2 PKCE 与任意 IMAP/SMTP 邮箱
- 内置 DeepSeek、OpenAI、智谱、Ollama 等模型接入，生成邮件摘要与快捷回复
- 本地 FTS5 全文检索、验证码离线识别与一键复制
- 本地 CLI 分级权限（默认关闭，永不开放发信与永久删除）

## 适用场景

- 在同一客户端统一收发管理多个个人/工作邮箱
- 用 AI 生成邮件摘要与回复建议
- 批量清理邮箱空间并保留重要邮件
- 通过命令行让 AI 代理整理邮件目录与规则

## 场景标签

 · 领域:桌面工具/邮件客户端

## 证据(README 行号)

> L7: 基于 Go 与 MyGo 构建的原生桌面邮件客户端，支持 macOS 与 Windows。
> L93: - **广泛模型接入**：内置 DeepSeek、OpenAI、通义千问、智谱 GLM、硅基流动、Moonshot Kimi、OpenRouter、Ollama 本地模型及自定义 OpenAI 兼容接口。

## 星数曲线

```mermaid
xychart-beta
    title "KevinXC5/plume 星数(近 13 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 21
    line [4, 5, 8, 9, 10, 11, 12, 14, 17, 18, 19, 20, 20]
```

2026-12-13 4 → 2027-01-02 20（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e89b38f2a697` · [字段定义](../../DATASET.md)*
