# hackoilll000/TRB-FLOW

⭐ 7 · Kotlin · MIT · 推送 2026-12-29 · [GitHub](https://github.com/hackoilll000/TRB-FLOW) · 个人维护

**Android 端全离线 AI 手机控制助手，本地 GGUF 模型驱动**

面向 Android 7.0+ 的开源离线 AI 代理应用：通过 llamacpp-kotlin 运行单文件量化 .gguf 模型（内置 SmolLM2 135M 与 Qwen 2.5 0.5B），配合 Vosk 离线语音识别（印式/美式英语、印地语）与自定义唤醒词实现免手操作，以 3D 光标在无障碍服务下代为点击外部应用，带 SafetyGate 敏感操作确认与 APK 完整性校验。需 3GB+ 内存，无需 root；三星设备无障碍绑定存在已知问题。由个人开发者维护，当前为 v1.0.0-beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 应用内搜索 Hugging Face 并离线运行量化 .gguf 模型，按 Eco/Balanced/Performance 内存档位选择
- Vosk 零云端离线语音识别与自定义唤醒词，支持飞行模式运行
- 8x 并行 HTTP Range 下载器，含分块续传与 SHA-256 校验
- SafetyGate 敏感命令需用户确认，API key 加密存于 Android Keystore

## 适用场景

- 在无网络环境下用语音控制手机执行应用操作
- 本地运行小型 LLM 进行离线对话
- 侧载场景下批量授权无障碍与受限设置

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Run single-file quantized .gguf LLMs via <code>io.github.ljcamargo:llamacpp-kotlin</code> (SmolLM2 135M Instruct &a
> L74: - **Local GGUF Language Models (`io.github.ljcamargo:llamacpp-kotlin`):** Search Hugging Face directly inside the a

## 星数曲线

```mermaid
xychart-beta
    title "hackoilll000/TRB-FLOW 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-26 5 → 2027-01-01 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `20f7c26ffa5f` · [字段定义](../../DATASET.md)*
