# mediacutlet/pocket-tank

⭐ 522 · C · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/mediacutlet/pocket-tank) · [官网](https://pocketank.com) · 个人维护

**让 14M 参数 LLM 在 ESP32-S3 上离线驱动虚拟鱼缸的完整项目**

从 260 亿参数教师模型蒸馏出 14.3M 参数 transformer（4-bit 后 7.56 MB），直接在 ESP32-S3 微控制器上从 flash 内存映射推理，为虚拟鱼输出目标与紧急度（如 seek_food urgency 8），无需网络。架构分三层：每帧运行的反射层、llama2.c 风格 4-bit 推理引擎的 LLM 顾问层、进度层。仓库含模型、蒸馏流水线、PC 模拟器（SDL3）、固件（ESP-IDF）与浏览器安装页，支持四款 Waveshare ESP32-S3 开发板和 QEMU 仿真。决策一次约 4 秒，与教师目标一致率 72%。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 14.3M 参数模型从 26B 教师蒸馏至 7.56 MB 4-bit，flash 直读、无网络运行
- llama2.c 风格 4-bit 推理引擎跑在第二核心，权重内存映射不复制
- 反射层每帧运行不阻塞模型，无 fallback 启发式，模型决策不被覆盖
- 蒸馏流水线完整开源：gen_traces/training/export_q4/eval 均在仓库内

## 适用场景

- 在口袋尺寸 AMOLED 设备上养一缸由 LLM 决策的虚拟鱼
- 学习如何在微控制器上部署 4-bit 量化小模型
- 复用其流水线从任意 Ollama 教师模型蒸馏任务专用小模型
- 开发前用 QEMU 或 SDL3 模拟器验证固件与模型行为

## 场景标签

`推理引擎` `模型量化` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: A 14-million-parameter transformer, distilled from a 26-billion-parameter
> L22: The fish aren't scripted. Each one periodically describes its situation to
> L69: |Runs on|A desktop GPU|ESP32-S3, from flash, no network|

## 星数曲线

```mermaid
xychart-beta
    title "mediacutlet/pocket-tank 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 278 --> 544
    line [300, 306, 312, 315, 318, 319, 327, 376, 435, 442, 447, 457, 461, 465, 478, 480, 481, 485, 492, 500, 503, 510, 512, 513, 514, 518, 522]
```

2026-12-02 300 → 2026-12-31 522（+222）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3ca445b9db38` · [字段定义](../../DATASET.md)*
