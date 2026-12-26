# KevinXC5/plume

⭐ 17 · Go · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/KevinXC5/plume) · [官网](https://kevinxc5.github.io/plume-site/) · 个人维护 · 中文 README

**给需要多邮箱管理的用户一款轻量原生桌面邮件客户端**

基于 Go 与 MyGo 构建、零 CGO 编译的原生桌面邮件客户端，支持 macOS 与 Windows。核心机制包括：IMAP/SMTP 多账号收发与统一收件箱、IMAP IDLE 实时推送与桌面常驻通知、SQLite（WAL+FTS5）本地缓存与全文检索、AES-256-GCM 加密存储授权码、Ed25519 验签增量更新。AI 部分内置多家模型供应商与本地模型的邮件摘要与回复建议生成。安装包体积小，从官网下载或源码构建（Go 1.27+）。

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

- 支持 Gmail、QQ、163、iCloud 及自定义 IMAP/SMTP 邮箱的多账号统一收发
- 内置 DeepSeek、OpenAI、通义千问、Ollama 等模型接口生成邮件摘要与回复建议
- 纯 Go 零 CGO 原生渲染，虚拟滚动与静置零 CPU 占用
- IMAP IDLE 实时推送与 FTS5 本地全文检索

## 适用场景

- 在同一客户端统一管理个人与工作多个邮箱
- 用本地或云端模型对邮件做摘要和生成回复建议
- 在不支持 Electron 的低内存设备上收发邮件

## 场景标签

 · 领域:效率/邮件工具

## 证据(README 行号)

> L7: 基于 Go 与 MyGo 构建的原生桌面邮件客户端，支持 macOS 与 Windows。
> L60: - **AI 助手**：内置 DeepSeek、OpenAI、通义千问、智谱 GLM、硅基流动、Moonshot Kimi、OpenRouter、Ollama 本地模型及自定义 OpenAI 兼容接口；设置页分为「模型供应商」与「

## 星数曲线

```mermaid
xychart-beta
    title "KevinXC5/plume 星数(近 10 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 18
    line [4, 5, 8, 9, 10, 11, 12, 14, 17, 17]
```

2026-12-13 4 → 2026-12-26 17（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `c6c4e47b912b` · [字段定义](../../DATASET.md)*
