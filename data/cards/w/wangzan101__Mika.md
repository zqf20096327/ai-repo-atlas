# wangzan101/Mika

⭐ 12,152 · Kotlin · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/wangzan101/Mika) · [官网](https://mikaphone.com) · 个人维护 · 中文 README

**Android 端上的 AI agent：代你操作应用与网页完成任务**

安装于 Android 手机的开源 AI agent，可在隐藏的后台屏幕上操作任意应用、浏览网页、运行 Python/Node/shell 沙箱、生成图片视频、接打电话并读写手机数据。通过读取屏幕与定位按钮来操作应用，无需逐应用集成，无需 root，本地无服务器，数据留在手机上。支持偏好记忆、把完成的任务转化为可复用技能、定时任务、MCP 扩展，并可通过 MCP 供豆包、Claude Code 等其他 AI 产品调用。模型需自备 API key 或账号登录，聊天/网页/文件功能需 Android 10+，操作应用需 Android 12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 独立后台屏幕运行，操作任意应用无需逐应用集成，无需 root
- 对话内 Linux 沙箱运行 Python、Node 与 shell 处理文件与绘图
- 记忆偏好并将演示过的操作步骤转为技能
- 支持 MCP 扩展，可被其他 AI 产品经 Mika MCP 调用

## 适用场景

- 一句话让它在后台比价、点外卖、存地点并回传表格
- 通话代接并生成摘要与待办
- 定时执行每日签到、监控降价等自动化任务
- 在电脑上的 Claude Code 中把任务派发到手机执行

## 场景标签

`AI 助手` `GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **The AI assistant that lives in your phone: say one sentence, and it gets the job done in the background.**
> L21:  🧩 Works with any app Reads the screen and finds buttons like a person, no per-app integration
> L88: 2. **Connect a model**: in Settings › Model, enter an API key, or just sign in with a ChatGPT, xAI or OpenRouter ac

## 星数曲线

```mermaid
xychart-beta
    title "wangzan101/Mika 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9867 --> 12359
    line [10074, 10135, 10192, 10268, 10460, 10623, 10704, 10776, 10834, 10883, 10971, 11178, 11242, 11296, 11329, 11361, 11422, 11469, 11625, 11698, 11767, 11845, 11936, 12012, 12063, 12110, 12152]
```

2026-11-27 10,074 → 2026-12-26 12,152（+2,078）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d5bf98c6165e` · [字段定义](../../DATASET.md)*
