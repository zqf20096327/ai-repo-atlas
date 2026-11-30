# dengxuezhao/TypeFree

⭐ 93 · Kotlin · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/dengxuezhao/TypeFree) · 个人维护 · 中文 README

**Android 端 AI 语音 + Rime 码表双引擎开源输入法**

基于 Kotlin/Compose 与 C++ librime 1.17.0 构建的 Android 原生输入法，打字侧提供 26 键三向手势、9 键拼音、6 种双拼、五笔 86/虎码/键道等码表导入与智能英文滑行输入；AI 侧支持 sherpa-onnx 端侧离线语音与 llama.cpp 本地 Qwen 0.8B 净写，或用户自备 API Key（BYOK）直连多家云端语音与 LLM 服务。采用 Open-Core 模式：GPL-3.0 开源核心，另提供含 Pro 付费席位激活的官方完整版 APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 librime 引擎与雾凇拼音，支持 .zip 方案包与预编译二进制双轨导入
- sherpa-onnx 离线语音 + llama.cpp 本地 Qwen 0.8B，零 Key 断网可用
- BYOK 直连 Gemini Live / DeepSeek / 阿里云百炼 / 豆包 / OpenAI / 本地 Ollama
- 端侧隐私脱敏引擎 LocalPiiRedactor 与无痕/敏感界面熔断

## 适用场景

- 需要五笔、双拼、音形等高效码表的 Android 用户
- 想让语音听写与帮写数据不出设备
- 用自有 API Key 在键盘内直接问 AI 与润色文本

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7:  Android 原生「智能英文 / librime 中文码表全键盘 + 端侧离线 / BYOK AI 语音与创作」双引擎输入法
> L33: - **想打字时**：原生 C++ `librime 1.17.0`（含 `librime-lua`）+ 26 键三向手势 / 9 键拼音（T9）+ **智能英文 QWERTY（滑行输入、自动纠错、下一词预测）** + 中英混输与
> L34: - **想说话或求助 AI 时**：既可**零 Key 纯端侧离线运行**（`sherpa-onnx` 离线语音 + `llama.cpp` 本地 Qwen 0.8B 净写/基础改写），也可用你自己的 API Key 直连 Gem

## 星数曲线

```mermaid
xychart-beta
    title "dengxuezhao/TypeFree 星数(近 17 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 0 --> 102
    line [3, 4, 5, 11, 34, 42, 46, 49, 54, 57, 59, 65, 68, 73, 80, 88, 93]
```

2026-11-10 3 → 2026-11-30 93（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1912da3966a9` · [字段定义](../../DATASET.md)*
