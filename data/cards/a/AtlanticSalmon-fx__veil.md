# AtlanticSalmon-fx/veil

⭐ 5 · TypeScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/AtlanticSalmon-fx/veil) · [官网](https://veil-demo.akndink.workers.dev) · 个人维护 · 中文 README

**自托管端到端加密团队聊天，群里可 @AI 并确认外发内容**

在自有 Cloudflare 账户或 Docker 服务器上运行的开源团队聊天应用：消息、群名、头像与附件以 MLS（RFC 9420）端到端加密，服务器只存密文，默认 30 天后删除。账户用 passkey 加 24 词恢复短语，无需手机号或邮箱，支持二维码添加设备、邀请链接、加密附件、待办与本地全文搜索。@AI 功能默认关闭、由群主开启，发送前弹窗勾选哪些消息作为上下文出加密范围，支持 Cloudflare Workers AI 或成员自带 Anthropic/OpenAI 兼容 API key，浏览器直连。README 注明尚未经第三方安全审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MLS（RFC 9420）端到端加密，支持 X-Wing 后量子密钥交换与密封发送
- @AI 发送前弹窗确认哪些消息离开加密，默认不含任何上下文
- passkey 登录、24 词恢复短语、无需手机号或邮箱
- 部署到自有 Cloudflare 账户约 15 分钟，或用 Docker 自托管

## 适用场景

- 小团队自托管一个服务器只存密文的加密群聊
- 想在群里用 AI 助手但要求先确认外发内容
- 不便用手机号注册、偏好 passkey 登录的团队

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  Open-source, end-to-end encrypted team chat you host yourself, with an AI you can @ in the group.
> L64: **@AI in group chats**
> L66: - Works out of the box with **Cloudflare Workers AI** on your own account (no API key needed, the deployer pays). M

## 星数曲线

```mermaid
xychart-beta
    title "AtlanticSalmon-fx/veil 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-20"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-14 4 → 2026-12-20 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `7ea5d9879dc4` · [字段定义](../../DATASET.md)*
