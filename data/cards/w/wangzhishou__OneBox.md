# wangzhishou/OneBox

⭐ 1,243 · Kotlin · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/wangzhishou/OneBox) · [官网](https://www.oneboxable.com) · 个人维护 · 中文 README

**安卓端 AI 智能体工具箱：语音驱动 90+ 本地工具**

面向安卓用户的免费 AI 智能体与工具箱应用，内置 107 个功能模块。核心机制：用户以自然语言下达指令，内置 agent 在应用沙箱与声明权限内调用 90+ 本地工具（PDF、图像、记账、文件管理）并串联多步任务；支持接入 OpenAI 兼容 API 多模型对话，或通过 LiteRT-LM 在设备端离线运行 Gemma 3 1B / Qwen3 0.6B；另含 124 种文件格式查看、设备端 OCR 与离线翻译。国内渠道构建版本不含本地聊天与翻译功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 驱动 90+ 应用内本地工具，多步任务链式执行，带超时与迭代限制
- 自带 API key 即可完整使用助手与 agent，兼容 OpenAI 格式端点
- LiteRT-LM 设备端离线聊天、翻译（Hy-MT3 1.8B）与照片文字识别（PP-OCRv6）
- 124 种文件格式查看与 107 个功能模块

## 适用场景

- 用一句话让 AI 代为完成图片转 PDF、记账等操作
- 无网络环境下离线对话、翻译和识别照片中的文字
- 替代多个独立应用查看和编辑各类文件

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7:  A free AI agent & toolbox for Android: say what you need and the built-in agent drives
> L40: - **An agent that drives the tools**: the AI agent can invoke 90+ in-app local tools (PDF processing, image editing
> L44: - **Models that run on the phone — fully offline**: download a local model (Gemma 3 1B or Qwen3 0.6B) inside the ap

## 星数曲线

```mermaid
xychart-beta
    title "wangzhishou/OneBox 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1094 --> 1251
    line [1107, 1142, 1158, 1178, 1186, 1188, 1189, 1194, 1197, 1199, 1200, 1204, 1207, 1208, 1209, 1213, 1224, 1230, 1231, 1233, 1238, 1238]
```

2026-11-08 1,107 → 2026-12-08 1,238（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `ea644adc5ad6` · [字段定义](../../DATASET.md)*
