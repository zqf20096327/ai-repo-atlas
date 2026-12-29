# dreamail-app/dreamail

⭐ 4 · Swift · MIT · 推送 2026-12-27 · [GitHub](https://github.com/dreamail-app/dreamail) · [官网](https://dreamail.app) · 个人维护

**本地优先的原生 macOS Gmail 客户端，可选 AI 助手**

基于 Gmail 官方 API（非 IMAP）的原生 macOS 邮件客户端：邮件本地加密存储、密钥存于 Keychain，支持离线读取与全文搜索，无中间服务器与遥测。内置 Google Chat/Calendar/Contacts/Drive 面板与基于 rPGP 的 OpenPGP 签名加密。AI 功能默认关闭，用户可选择 Ollama、Apple 端侧模型或自带 key 接入托管服务商，用于撰写、摘要与分类。需 Apple silicon 与 macOS 27+，要求用户自行创建 Google OAuth client。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 使用 Gmail 自有 API，标签/线程/过滤器与网页版一致
- 本地优先：邮件加密存储于本机，支持离线搜索
- 内置 OpenPGP 签名与加密（rPGP，密钥存 Keychain）
- AI 助手可选 Ollama/Apple 端侧模型或自带 key 的托管服务商

## 适用场景

- 在 Mac 上以原生应用管理多个 Gmail 账户
- 对邮件进行端到端签名和加密
- 断网时读取并搜索本地邮件存档
- 用本地模型对邮件做撰写、摘要与分类

## 场景标签

 · 领域:办公/邮件工具

## 证据(README 行号)

> L5: A native, local-first Gmail client for macOS. Fast, keyboard-driven and
> L33: |**AI, your choice**|Off until you turn it on. Run a model on your Mac, or bring your own key.|
> L184: Write, rewrite, summarise and ask about your mail. Run it on your Mac with

## 星数曲线

```mermaid
xychart-beta
    title "dreamail-app/dreamail 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-28 4 → 2026-12-29 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8b079a17eef0` · [字段定义](../../DATASET.md)*
