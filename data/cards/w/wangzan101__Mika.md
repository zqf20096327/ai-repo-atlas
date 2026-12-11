# wangzan101/Mika

⭐ 11,178 · Kotlin · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/wangzan101/Mika) · [官网](https://mikaphone.com) · 个人维护 · 中文 README

**Android 端侧 AI 助手：一句话让它在后台替你操作应用**

运行在 Android 手机上的开源 AI agent，通过悬浮胶囊、长按电源键或微信/飞书接收指令，在独立后台屏幕上代替用户操作应用与浏览网页，并提供文件处理（内置 Linux 沙盒运行 Python/Node/shell）、图片视频生成、AI 接打电话、手机数据读写与定时自动化任务。无 Mika 服务器，数据只发往用户自选的模型；无需 root，操作应用需配对一次无线调试。默认 Ask 模式在花钱前确认。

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

- 后台独立屏幕操作任意应用，无需按应用逐一集成，无需 root
- 内置 Linux 沙盒可运行 Python/Node/shell，支持图表、PDF、Excel 等任务
- AI 接打电话（标准模式语音识别+LLM+合成，或 Realtime），挂断后给出摘要
- 演示一次即可把操作步骤保存为技能，记忆用户偏好；支持 MCP 扩展

## 适用场景

- 说一句话让它在美团、大众点评等应用里比价、收藏、下单
- 看视频时让它在后台订餐、比手机、汇总网页观点
- 让 AI 帮忙接打电话并整理通话摘要与待办
- 设置每天定时签到、检查 GitHub issues 并排序

## 场景标签

`AI 助手` `视频生成` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **The AI assistant that lives in your phone: say one sentence, and it gets the job done in the background.**
> L7: It operates apps, browses the web, runs code, makes images and videos, answers and places calls, and reads and write
> L113: Presets for DeepSeek, 通义千问, 阿里云百炼 Token Plan, Kimi, 智谱, 智谱 Coding Plan, 硅基流动, 火山方舟, 火山方舟 Coding Plan, 火山方舟 Agent P

## 星数曲线

```mermaid
xychart-beta
    title "wangzan101/Mika 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 8111 --> 11456
    line [8389, 8515, 8606, 8713, 8854, 8963, 9088, 9173, 9296, 9438, 9621, 9772, 9991, 10074, 10135, 10192, 10268, 10460, 10623, 10704, 10776, 10834, 10883, 10971, 11178, 11178]
```

2026-11-12 8,389 → 2026-12-11 11,178（+2,789）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `9ab34b787cab` · [字段定义](../../DATASET.md)*
