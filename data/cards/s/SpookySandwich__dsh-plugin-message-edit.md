# SpookySandwich/dsh-plugin-message-edit

⭐ 38 · JavaScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/SpookySandwich/dsh-plugin-message-edit) · 个人维护 · 中文 README

**DSH 插件：编辑已发消息并从该轮重新生成对话**

面向 DSH（DeepSeek Harness）的 cordis 插件，提供消息编辑与对话分支功能：将鼠标悬停消息后点铅笔修改（可增删图片），DSH 从该轮重新回答并保留原对话；用版本切换控件或版本树查看所有分支。新分支沿用当前版本的会话模式与权限设置；可在设置中把同一对话的多版本合并为侧栏入口，字号跟随 DSH 外观设置。经 dsh plugin 命令安装，支持 web 与 desktop 两种 profile，已在 DSH 0.4.0-rc.2 和 0.4.1-alpha.1 上验证。部分代码来自 Moeblack 的 dsh-message-edit (MIT)。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编辑已发送消息（含移除或添加图片）后从该轮重新回答
- 版本切换控件与版本树查看全部分支，原对话保留
- 新分支沿用当前版本的会话模式和权限设置
- 支持将同一对话多版本合并为侧栏入口并跳转匹配版本

## 适用场景

- 发现提问有误时改掉已发消息并重新生成回答
- 在同一问题上对比多个回答分支
- 侧栏中按版本组织和管理同一对话的多次编辑

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: 改掉之前发过的问题，DSH 会从那一轮重新回答。原来的对话也会保留。
> L12: dsh plugin --profile web add dsh-plugin-message-edit
> L15: 桌面版把 `web` 换成 `desktop`。安装后重启 DSH。编辑和重试已在 DSH `0.4.0-rc.2` 和 `0.4.1-alpha.1` 上验证。

## 星数曲线

```mermaid
xychart-beta
    title "SpookySandwich/dsh-plugin-message-edit 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-30", "2027-01-02"]
    y-axis "stars" 33 --> 39
    line [34, 35, 36, 37, 38, 38]
```

2026-12-04 34 → 2027-01-02 38（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `07180fb50eb6` · [字段定义](../../DATASET.md)*
