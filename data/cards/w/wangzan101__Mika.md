# wangzan101/Mika

⭐ 11,361 · Kotlin · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/wangzan101/Mika) · [官网](https://mikaphone.com) · 个人维护 · 中文 README

**安卓本地 AI agent：一句话让它在手机上代操作应用与网页**

运行在 Android 设备上的开源 AI agent 应用，单个 APK 安装，无服务器、无需 root。它通过读屏与点击像人一样操作任意应用与网页，后台独立屏幕运行不打扰用户；还支持在手机上运行 Python/Node/shell 的 Linux 沙箱、图片视频生成、AI 接打来去电、手机数据读写、定时自动化任务，以及把完成的任务固化为可复用技能。模型由用户自选 API key 接入，Mika 本身免费；操作手机应用需通过无线调试配对向导设置。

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

- 后台独立屏幕操作任意应用，无需逐应用集成
- 每次对话自带 Linux 沙箱，运行 Python、Node 和 shell
- AI 接听/拨打电话，挂断后生成摘要与待办
- 定时任务、偏好记忆与一次演示即固化为技能

## 适用场景

- 在微信里发一句话，让 Mika 后台比价奶茶店并回传表格
- 让 AI 自动签到、每天 8 点检查 GitHub 新 issue 并排序 bug
- 把收据照片整理成 PDF、把录音转成会议纪要
- 开车不方便时让 AI 代接电话并整理待办

## 场景标签

`视频生成` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **The AI assistant that lives in your phone: say one sentence, and it gets the job done in the background.**
> L7: It operates apps, browses the web, runs code, makes images and videos, answers and places calls, and reads and write
> L23:  🔒 Your data stays on your phone No Mika server; it talks only to the model you pick
> L79: 2. **Connect a model**: in Settings › Model, enter an API key, or just sign in with a ChatGPT, xAI or OpenRouter ac

## 星数曲线

```mermaid
xychart-beta
    title "wangzan101/Mika 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 8604 --> 11611
    line [8854, 8963, 9088, 9173, 9296, 9438, 9621, 9772, 9991, 10074, 10135, 10192, 10268, 10460, 10623, 10704, 10776, 10834, 10883, 10971, 11178, 11242, 11296, 11329, 11361]
```

2026-11-16 8,854 → 2026-12-15 11,361（+2,507）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `51116ea64446` · [字段定义](../../DATASET.md)*
