# VinceGHER/openwren

⭐ 256 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/VinceGHER/openwren) · [官网](https://openwren.app) · 个人维护

**本地加密邮件客户端：AI 帮你写回信、改写与摘要**

基于 Rust 与 React 的开源邮件客户端，支持 Gmail、Outlook 及任意 IMAP 账户合并收件箱；邮件以加密数据库存储在本机、密码存于系统密钥环，内置多年期本地全文搜索、跟踪器移除、钓鱼/伪造发件人提示、定时发送与撤回等完整邮件功能。AI 功能默认关闭，开启后仅发送用户请求的文本且先在本机掩码个人信息；可选 OpenWren AI 付费服务或自行接入模型服务器（如 Ollama）。提供 apt/dnf 仓库、AppImage、Windows 安装包、macOS DMG 与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 写回信、选中文本改写、会话摘要，发送前可预览且个人信息本机掩码
- 邮件加密存储本机，密码存系统密钥环，支持自建模型服务器接入
- Gmail/Outlook/IMAP 多账户合并收件箱，本地索引多年期搜索
- 跟踪器移除、钓鱼提示、30 万封邮件级性能基准数据公开

## 适用场景

- 在 Linux/macOS/Windows 上用一个客户端统一管理多个 IMAP 邮箱
- 让 AI 起草回复与摘要，同时保持邮件不出本机
- 清理营销邮件跟踪器并识别可疑发件人

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: The private mail app that writes with you. Its AI writes a reply from a few words,
> L55: - **Open source.** Apache-2.0. Every line is public: read it, build it, fork it.
> L204: "Write for me" turns a few words into a reply or a new mail. Select text to have it rewritten, and see the change 

## 星数曲线

```mermaid
xychart-beta
    title "VinceGHER/openwren 星数(近 15 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 224 --> 257
    line [226, 231, 235, 234, 237, 239, 243, 244, 246, 247, 249, 250, 254, 255, 255]
```

2026-12-12 226 → 2027-01-02 255（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `13b267c189ce` · [字段定义](../../DATASET.md)*
