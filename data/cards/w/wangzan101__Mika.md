# wangzan101/Mika

⭐ 12,424 · Kotlin · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/wangzan101/Mika) · [官网](https://mikaphone.com) · 个人维护 · 中文 README

**Android 本地 AI Agent：一句话代你操作应用与网页完成任务**

安装于 Android 手机上的开源 AI 助手，通过读取屏幕与模拟点击操作任意应用和网页，无需 root、无自有服务器，数据留在手机端。核心机制：独立后台屏幕运行不打扰前台、任务完成后沉淀为技能、记忆用户偏好。功能覆盖应用操作、浏览器、Linux 沙箱跑 Python、图像/视频生成、AI 接打电话、定时自动化，并可通过 MCP 被其他 AI 产品调用。模型需用户自备 API key 或账号登录。操作手机应用需 Android 12+ 并完成无线调试配对。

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

- 后台屏幕操作任意应用与网页，无需按应用集成、无需 root
- 模型自选：支持 26+ 提供商预设及 OpenAI/Anthropic/Gemini/OpenAI Responses 兼容端点
- 内置 Linux 沙箱运行 Python/Node/shell 处理文件与绘图
- MCP 扩展与其他 AI 产品（豆包、Manus、Claude Code 等）可远程调用

## 适用场景

- 一句话在美团复购上次外卖、把小红书收藏的咖啡馆存进大众点评
- 朗读录音转会议纪要、合并截图表格为 Excel、画消费图表
- 设置每日定时任务如签到、检查 GitHub issues 并排序
- 让 AI 代接电话并生成摘要与待办

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: It operates apps, browses the web, runs code, makes images and videos, answers and places calls, and reads and write
> L21:  🧩 Works with any app Reads the screen and finds buttons like a person, no per-app integration
> L123: Presets for DeepSeek, 通义千问, 阿里云百炼 Token Plan, Kimi, 智谱, 智谱 Coding Plan, 硅基流动, 火山方舟, 火山方舟 Coding Plan, 火山方舟 Agent P

## 星数曲线

```mermaid
xychart-beta
    title "wangzan101/Mika 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10536 --> 12561
    line [10704, 10776, 10834, 10883, 10971, 11178, 11242, 11296, 11329, 11361, 11422, 11469, 11625, 11698, 11767, 11845, 11936, 12012, 12063, 12110, 12152, 12178, 12220, 12317, 12361, 12393, 12393]
```

2026-12-04 10,704 → 2027-01-02 12,393（+1,689）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0c7d90134d6a` · [字段定义](../../DATASET.md)*
