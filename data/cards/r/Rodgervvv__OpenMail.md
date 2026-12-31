# Rodgervvv/OpenMail

⭐ 3 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Rodgervvv/OpenMail) · [官网](https://openmail.rodger.top/) · 个人维护 · 中文 README

**开源桌面邮件客户端，本地缓存，可选自带 AI 模型自动分类邮件**

OpenMail 是一款面向 macOS 和 Windows 的开源桌面邮件客户端，通过 IMAP/SMTP 连接用户已有的邮箱，邮件缓存在本地 SQLite，凭据经系统 safeStorage 加密。可选接入用户自己的 AI 模型（Anthropic、Google 或 OpenAI 兼容端点），按用户自写的说明对每封新邮件生成类别、优先级与是否需回复判定；提供 Important、To do、Verification codes 等可配置的智能看板，规则需预览确认后生效。AI 为可选项，禁用时不发送 AI 请求。安装包未签名/未公证，首次启动需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自定义类别规则：模型为每封新邮件生成类别、优先级、needs-reply 判定
- Bring your own model：协议、Base URL、模型与密钥均可自设，保存前需实测通过
- 本地优先：SQLite 缓存 + safeStorage 加密凭据，验证码邮件与重要邮件分离
- 可选跨设备同步（文件夹/Git/WebDAV/libSQL），仅同步类别与 AI 判定，不含邮件正文

## 适用场景

- 将已有 IMAP 邮箱接入统一桌面客户端并本地缓存
- 用自己的模型和自定义规则自动给收件箱分类排优先级
- 把登录验证码与需要决策的邮件分开管理

## 场景标签

 · 领域:效率工具/邮件客户端

## 证据(README 行号)

> L9:  OpenMail is an open-source desktop email client for macOS and Windows. Connect
> L26: directly to the mailbox you already have, cache mail locally, and let an AI
> L45: No OAuth app. No inbox hosted by this project. AI is optional.

## 星数曲线

```mermaid
xychart-beta
    title "Rodgervvv/OpenMail 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3f8516c06260` · [字段定义](../../DATASET.md)*
