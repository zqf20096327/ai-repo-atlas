# mediacutlet/pocket-tank

⭐ 376 · C · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/mediacutlet/pocket-tank) · [官网](https://pocketank.com) · 个人维护

**在 ESP32-S3 上用 14M 参数 LLM 驱动虚拟鱼缸的嵌入式项目**

完整项目包含训练好的 14.3M 参数模型、蒸馏流水线、PC 模拟器与固件：鱼的状态被编码为一行文本，由从 26B 教师模型蒸馏而来的 4-bit 模型（7.56 MB）补全目标与紧急度，反射层将其转为运动。模型以 llama2.c 风格推理引擎在 ESP32-S3 第二核运行，权重从 flash 内存映射。消费者可经浏览器安装页一键刷入；开发者可用 SDL3 模拟器、QEMU 或 ESP-IDF 编译，也可用 Ollama 教师模型重跑蒸馏。当前版本 v0.4.4（alpha）。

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

- 14.3M 参数 4-bit 模型（7.56 MB）从 flash 直接内存映射运行，无网络无云端
- 三层架构：反射层每帧运动、LLM 顾问仅在状态变化时被询问、进度层持久化
- 提供完整蒸馏流水线：trace 生成、tokenizer 训练、4-bit 导出、教师一致性评估
- 浏览器安装页免工具链刷入，支持 OTA 更新与四款 Waveshare 板型

## 适用场景

- 在 AMOLED 掌上设备上养一缸由 LLM 决策的虚拟鱼
- 在 QEMU 中体验嵌入式 LLM 推理的启动与决策过程
- 用 Ollama 教师模型重新蒸馏并训练自己的小模型
- 为其他 ESP32-S3/P4 屏幕板做社区移植

## 场景标签

`推理引擎` `微调` · 领域:训练与推理

## 证据(README 行号)

> L5: A 14-million-parameter transformer, distilled from a 26-billion-parameter
> L22: The fish aren't scripted. Each one periodically describes its situation to
> L85: - **LLM advisor** (`llm/`). A llama2.c-style 4-bit inference engine, a

## 星数曲线

```mermaid
xychart-beta
    title "mediacutlet/pocket-tank 星数(近 22 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 262 --> 386
    line [272, 274, 275, 278, 282, 284, 285, 286, 288, 289, 290, 292, 293, 294, 300, 306, 312, 315, 318, 319, 327, 376]
```

2026-11-11 272 → 2026-12-10 376（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b647d7303070` · [字段定义](../../DATASET.md)*
