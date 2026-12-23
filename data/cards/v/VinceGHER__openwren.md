# VinceGHER/openwren

⭐ 247 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/VinceGHER/openwren) · [官网](https://openwren.app) · 个人维护

**开源隐私邮件客户端，AI 辅助写回信、改写与摘要**

用 Rust 与 React 构建的桌面邮件客户端，支持 Gmail、Outlook 及任意 IMAP 账户合并收件箱。AI 功能包括从几个词生成完整回复、改写选中句子、总结长对话，且仅发送用户请求的文本并先在本机掩码个人敏感信息。邮件以加密数据库存储在本机，密码存于系统钥匙串，内置追踪器移除与钓鱼警告。提供 Linux apt/dnf/AppImage/AUR、Windows 安装包与 macOS dmg，也可从源码构建。AI 默认关闭，可用付费服务或自建模型服务器。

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

- AI 写回信/改写/摘要，发送前本机掩码个人敏感信息
- Gmail、Outlook 及任意 IMAP 账户合并到一个收件箱
- 本机全文索引支持 from:/before: 等过滤的多年期搜索
- 内置追踪图片移除、钓鱼/仿冒发件人警告

## 适用场景

- 把多个邮箱账户放进一个桌面客户端统一管理
- 用 AI 从简短提示快速起草邮件回复
- 在本地搜索多年积累的邮件并按附件/日期筛选
- 屏蔽邮件追踪并识别可疑发件人

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: The private mail app that writes with you. Its AI writes a reply from a few words,
> L9: Free and open source, for Linux, Windows and macOS.
> L47: The AI is optional and off until you switch it on. **OpenWren AI** costs $9 a month

## 星数曲线

```mermaid
xychart-beta
    title "VinceGHER/openwren 星数(近 10 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 224 --> 249
    line [226, 231, 235, 234, 237, 239, 243, 244, 246, 247]
```

2026-12-12 226 → 2026-12-23 247（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `da4d6bf8230f` · [字段定义](../../DATASET.md)*
