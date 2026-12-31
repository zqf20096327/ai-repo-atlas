# 0xPD33/commonplace

⭐ 45 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/0xPD33/commonplace) · [官网](https://askcommonplace.app/) · 个人维护

**Android 离线 AI 研究助手：本地模型从手机内资料包作答并附引用**

面向 Android 的离线研究助手：从手机本地存储的 Wikipedia、Wikidata、Wikivoyage 等参考资料包中检索并生成带引用的回答，应用不含 INTERNET 权限，由系统层面阻断网络。桌面端预先切分文本并构建索引，手机一次性下载导入（SHA-256 校验）。Pixel 10 上 Gemma 4 E2B 经 Tensor G5 NPU 生成（首字约 0.9 秒，约 40 tokens/s），其他手机经 llama.cpp 在 CPU 运行 Ling-3.0-tiny 或 MiniCPM5-2B。要求 64 位 ARM、Android 12+、8 GB RAM，APK 96.5 MB，资料总量上限 50 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无 INTERNET 权限，Android 系统层面阻断网络，完全离线运行
- 每个回答附引用，可打开引用查看原文、署名与许可
- Pixel 10 上 Gemma 4 E2B 在 Tensor G5 NPU 生成，其他手机经 llama.cpp 用 CPU
- 可按资料包开关来源，含诊断页测速与本地语音输入/朗读包

## 适用场景

- 无网络环境下在手机上查询旅行、医疗、常识类问题并获得带引用的回答
- 在 GrapheneOS 等无 Google Play Services 的设备上使用本地 AI 问答
- 离线比对两个事物并读取 Wikidata 事实

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: Commonplace is an offline research assistant for Android. You ask a question, and it answers from Wikipedia and othe
> L5: On a Pixel 10, Gemma 4 E2B writes the answer on the Tensor G5 NPU: the first word comes in about 0.9 seconds and the

## 星数曲线

```mermaid
xychart-beta
    title "0xPD33/commonplace 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-20", "2026-12-22", "2026-12-26", "2026-12-31"]
    y-axis "stars" 39 --> 47
    line [40, 41, 42, 43, 45, 46, 45, 45]
```

2026-12-02 40 → 2026-12-31 45（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `88adbb1c9658` · [字段定义](../../DATASET.md)*
