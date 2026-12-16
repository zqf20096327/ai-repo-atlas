# wangzhishou/OneBox

⭐ 1,266 · Kotlin · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/wangzhishou/OneBox) · [官网](https://www.oneboxable.com) · 个人维护 · 中文 README

**安卓 AI 智能体与工具箱：语音指令驱动 90+ 内置工具**

面向安卓用户的一站式工具箱应用，共 107 个功能模块，覆盖图片编辑、滤镜、格式转换、PDF/文档处理、OCR、翻译、水印、证件照等；内置 AI 助手通过自然语言调用 90+ 本地工具并串联多步任务，本地工具在设备端运行，仅对话内容联网。支持接入任意 OpenAI 兼容 API key 使用多模型对话与文生图，并可在应用内下载 Gemma 3 1B、Qwen3 0.6B 等模型经 LiteRT-LM 完全离线运行（Google Play 与 FOSS 构建）。国内渠道构建对本地聊天/翻译编译为桩，OCR 在所有构建可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Agent 调用 90+ 应用内本地工具，支持多步任务链，含超时与迭代限制
- 应用内下载模型（Gemma 3 1B / Qwen3 0.6B / Hy-MT3 1.8B）经 LiteRT-LM 离线运行
- 支持任意 OpenAI 兼容 API key 与自定义引擎/端点
- 124 种文件格式内置打开，含离线 PP-OCRv6 OCR

## 适用场景

- 用一句话完成图片转 PDF、记账、生成待办等日常操作
- 离线使用聊天、翻译与照片识字功能
- 替代多个独立应用打开与处理文件

## 场景标签

`AI 助手` `聊天机器人` `图像生成` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L7:  A free AI agent & toolbox for Android: say what you need and the built-in agent drives
> L39: - **Bounded by its own permissions**: everything the agent does stays inside the app's own Android sandbox and decl
> L82: OneBox ships **107 feature modules**. Local tools run entirely on-device; only the conversation with your chosen AI

## 星数曲线

```mermaid
xychart-beta
    title "wangzhishou/OneBox 星数(近 22 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1182 --> 1273
    line [1189, 1194, 1197, 1199, 1200, 1204, 1207, 1208, 1209, 1213, 1224, 1230, 1231, 1233, 1238, 1243, 1254, 1256, 1257, 1261, 1262, 1266]
```

2026-11-17 1,189 → 2026-12-16 1,266（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e10c9a156845` · [字段定义](../../DATASET.md)*
