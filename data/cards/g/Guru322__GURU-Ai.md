# Guru322/GURU-Ai

⭐ 1,173 · JavaScript · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/Guru322/GURU-Ai) · [官网](http://guru.is-a.dev/) · 个人维护

**WhatsApp 聊天机器人：手机（Termux/Node.js）即可部署**

一个基于 Node.js 的 WhatsApp 机器人，通过配对码将 WhatsApp 账号连接为机器人会话，支持以「.」前缀调用命令（如 .ping/.menu/.list/.alive）、服务器监听 5000 端口提供配对界面与连接状态。配置需提供 MongoDB 连接 URI、手机号与所有者列表，可编辑 config.js 设置机器人名称、贴纸水印等。仓库主题标签含 chatgpt/openai/termux，README 正文未展示具体 AI 功能说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 配对码方式连接 WhatsApp（Linked Devices）
- 前缀命令系统：.ping/.menu/.list/.alive 等
- MongoDB 作为外部存储依赖，config.js 自定义贴纸水印等设置

## 适用场景

- 在 Termux 或服务器上运行自己的 WhatsApp 机器人
- 通过聊天命令查询机器人状态与命令菜单

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L41: PHONE_NUMBER=&lt;Your WhatsApp phone number with country code&gt;
> L61: Open WhatsApp > Linked Devices > Link a Device > Link with phone number and enter the pairing code to connect.

## 星数曲线

```mermaid
xychart-beta
    title "Guru322/GURU-Ai 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1167 --> 1174
    line [1168, 1169, 1170, 1169, 1170, 1171, 1172, 1173, 1173]
```

2026-11-25 1,168 → 2026-12-24 1,173（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `c8b798468476` · [字段定义](../../DATASET.md)*
