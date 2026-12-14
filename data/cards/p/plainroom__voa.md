# plainroom/voa

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/plainroom/voa) · [官网](https://voa.email/) · 组织维护

**本地优先、集成 Apple Intelligence 的 Mac 邮件客户端**

面向重度邮件使用者的 Mac 桌面邮件客户端：将 Gmail、个人 Outlook/Hotmail 与任意 IMAP/SMTP 账户合并为单一收件列表，以 done/star/remind me 三种操作处理消息，收件清空后显示照片。邮件与令牌存储在本地数据库，无服务端；渲染于隔离框架，不执行脚本。Apple Intelligence 在本机运行摘要、标签、翻译与朗读；⌘J 可选调用用户自己的 Claude Code。仅支持 Apple silicon，从源码构建（Node.js 24+、Rust、Tauri v2）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账户合并单一收件列表，键盘驱动操作（j/k、e、s、h 等）
- Apple Intelligence 本机运行摘要、标签、翻译与 Speak（macOS 26）
- 本地数据库存储，邮件在隔离框架中渲染且不运行脚本
- Gmail OAuth/微软客户端自建凭据或 IMAP/SMTP 三种接入方式

## 适用场景

- 把 Gmail、Outlook 和 IMAP 账户放进同一个收件箱处理
- 用键盘快捷键快速清空收件箱并设置稍后提醒
- 在本地设备上处理邮件、不依赖邮件客户端服务端

## 场景标签

 · 领域:效率工具/邮件客户端

## 证据(README 行号)

> L7: voa is a small desktop mail client for people who read mail for a living and want it to end. Every account (Gmail, a
> L11: Download for Mac. Apple silicon only. Best on macOS 26, where summaries, labels, translation and Speak run on your 
> L13: Apple Intelligence stays on your Mac. Claude is optional: ⌘J uses your own Claude Code, and ⌘⇧J speaks a request.

## 星数曲线

```mermaid
xychart-beta
    title "plainroom/voa 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-14"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-14 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e3e77a7c9dda` · [字段定义](../../DATASET.md)*
