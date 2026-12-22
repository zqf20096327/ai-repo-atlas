# estebanbaigts/Yumi

⭐ 20 · Swift · MIT · 推送 2026-12-04 · [GitHub](https://github.com/estebanbaigts/Yumi) · [官网](https://estebanbaigts.github.io/Yumi/) · 个人维护

**住在刘海里的 macOS AI 助手：执行前先请求确认**

面向 macOS 用户的桌面 AI 伴侣应用，驻留在屏幕刘海处，通过自然语言完成提醒、日历事件、笔记、Notion 任务等小操作。关键机制是执行前展示将要发生的改动并等待用户点击确认，执行后核验结果是否真实存在；模型只生成计划，本地代码校验工具与参数后才运行，敏感操作（系统文件夹、sudo、付款）直接拒绝。无需账号与遥测，默认用 Apple 端侧模型或简单模式。当前为公开 alpha，安装包未经 Apple 公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 所有写入操作执行前展示内容并等待用户确认，执行后核验结果
- 单一权限管理器：密钥、系统文件夹、付款与 sudo 直接拒绝
- 默认运行 Apple 端侧模型或简单模式，数据不离开本机
- 通过 Claude Code hooks 在刘海内展示每个会话的任务进度与权限请求

## 适用场景

- 用自然语言添加提醒、日历事件和待办文件
- 在刘海内查看并批准 Claude Code 会话的权限请求
- 无账号、无遥测环境下使用本地端侧模型的桌面助手

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  The little AI in your notch that asks before it acts.
> L54: **Lives in your notch.** Not another chat window: he sits at the top of your screen, shows what matters now, and so

## 星数曲线

```mermaid
xychart-beta
    title "estebanbaigts/Yumi 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-23 20 → 2026-12-22 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b4b4beb04c0a` · [字段定义](../../DATASET.md)*
