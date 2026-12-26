# SpookySandwich/dsh-plugin-message-edit

⭐ 37 · JavaScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/SpookySandwich/dsh-plugin-message-edit) · 个人维护 · 中文 README

**DSH 聊天插件：编辑已发消息并从该轮重新生成**

面向 DSH（DeepSeek Harness）的插件，提供消息编辑与会话分支功能：将鼠标悬停在消息上点铅笔即可修改已发送的问题，可同时增删图片，修改后从该轮重新回答；用 ‹ 2/2 › 切换版本或打开版本树查看所有分支，原对话保留。在设置中可将同一对话的多个版本合并为侧栏单一入口。通过 dsh plugin 命令安装，支持 web 与 desktop 两种 profile，安装后需重启 DSH。部分代码来自 Moeblack 的 dsh-message-edit（MIT）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 修改已发送消息（含增删图片）后从该轮重新回答
- ‹ 2/2 › 切换器与版本树查看全部对话分支
- 设置中可将同一对话的多个版本合并为侧栏单一入口
- 支持 web 与 desktop 两种 profile 安装

## 适用场景

- 发出去的问题写错了，改一下从那一轮重问
- 同一个问题试不同问法，在多个回答版本间切换
- 整理侧栏：把同一对话的多个分支合并成一个入口

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: 改掉之前发过的问题，DSH 会从那一轮重新回答。原来的对话也会保留。
> L17: 把鼠标移到消息上，点铅笔修改。修改时也可以移除或添加图片。用 `‹ 2/2 ›` 切换版本，或打开 **版本** 查看所有分支。

## 星数曲线

```mermaid
xychart-beta
    title "SpookySandwich/dsh-plugin-message-edit 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-26"]
    y-axis "stars" 32 --> 38
    line [33, 34, 35, 36, 37, 37]
```

2026-11-27 33 → 2026-12-26 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `aa1ae9bc804b` · [字段定义](../../DATASET.md)*
