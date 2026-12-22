# Rajkumarbhakta/TooAi

⭐ 29 · Kotlin · MIT · 推送 2026-11-17 · [GitHub](https://github.com/Rajkumarbhakta/TooAi) · 个人维护

**离线 Android 端 AI 工具箱：本地聊天/改写/扫描/抠图**

一个离线优先的 Android 应用，集成多个端上 AI 功能：基于 LiteRT-LM 在手机本地运行小型开放模型进行聊天与全文改写（润色/摘要/校对），并用 ML Kit 实现文档扫描、条码识别、OCR 文字识别与主体分割抠图、贴纸制作。用户需自行导入 .task 或 .litertlm 模型文件，应用不内置模型。无账号、无广告、无分析上报，数据留存本地。支持 APK 下载或 Gradle 源码构建，AI 功能要求 Android 12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LiteRT-LM 端上运行 Gemma 3、Qwen2.5 等小模型，支持 CPU/GPU 与飞行模式
- AI Writer 系统级文本改写：任意应用选中文本后润色/摘要/校对并回写
- ML Kit 实现文档扫描（导出 PDF）、OCR、条码扫描与背景移除
- 无账号/广告/分析，模型文件由用户自行导入

## 适用场景

- 无网络环境下在手机上与本地模型对话
- 在任何应用中选中文本直接改写或摘要
- 扫描单据并保存为 PDF、从照片提取文字
- 给照片去除背景并制作贴纸

## 场景标签

`OCR` `聊天机器人` `AI 写作` `图像视频处理` · 领域:对话与助手

## 证据(README 行号)

> L5: **AI that never leaves your phone.** TooAi is an offline-first Android toolkit: chat with a language
> L31: Import a model file and chat with it entirely on the device. TooAi runs on LiteRT-LM, so small open
> L88: - Every AI feature runs on the device

## 星数曲线

```mermaid
xychart-beta
    title "Rajkumarbhakta/TooAi 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-23 29 → 2026-12-22 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8efc9451c0be` · [字段定义](../../DATASET.md)*
