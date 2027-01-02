# kevinmm44z/esp32-s3-offline-llm-spanish

⭐ 7 · C++ · 推送 2026-12-24 · [GitHub](https://github.com/kevinmm44z/esp32-s3-offline-llm-spanish) · 个人维护

**在 ESP32-S3 上 100% 离线运行西班牙语微型 LLM**

在 ESP32-S3 N16R8 微控制器上通过 Arduino IDE 运行两个从零以西班牙语训练的 nano-LLM（Lyrion-X 8.56M、Lyrion-OSOB 7M，Q4_0 量化），全程无 Wi-Fi、无 API、无外部库。自研 C/C++ 推理引擎实现 Q4_0×Q8_0 整数点积、双核并行与 PSRAM 内存管理，串口交互，约 2.5 tok/s；README 提供烧录步骤、PC 端 llama.cpp 测试方法与实测输出。限制：上下文 256/128 tokens，仅适配 8 MB PSRAM 的 N16R8 板型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零外部库的自研 C/C++ Llama 推理引擎，双核并行加速
- SentencePiece BPE 分词器支持西班牙语重音、ñ 等字符
- 两个 Q4_0 模型（4.94/4.05 MiB）可直接烧录到 Flash
- Lyrion-X 支持聊天、短篇叙事与 Scratchpad 逐步算术

## 适用场景

- 无网络的嵌入式设备上运行西班牙语文本生成
- 在微控制器上做 LLM 边缘推理实验
- PC 端用 llama.cpp 快速试玩 GGUF 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Ejecuta un modelo de lenguaje (LLM) en español 100% offline dentro de un ESP32-S3 N16R8 usando Arduino IDE, sin Wi-
> L17: > **Resumen:** Motor de inferencia **Llama en C/C++** para **ESP32-S3 N16R8** (16 MB Flash, 8 MB OPI PSRAM) que eje

## 星数曲线

```mermaid
xychart-beta
    title "kevinmm44z/esp32-s3-offline-llm-spanish 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-26 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `54992bef62e4` · [字段定义](../../DATASET.md)*
