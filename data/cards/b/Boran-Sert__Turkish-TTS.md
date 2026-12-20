# Boran-Sert/Turkish-TTS

⭐ 11 · Python · Apache-2.0 · 推送 2026-10-09 · [GitHub](https://github.com/Boran-Sert/Turkish-TTS) · 个人维护 · 中文 README

**土耳其语文本转语音库：封装 Trendyol 微调权重，提供流式合成**

将 Trendyol 在 VoxCPM2 上微调的土耳其语 TTS 权重以三种形态提供：Python 库（synthesize/save/stream/clone 等 API）、HTTP 与 WebSocket 服务（逐句流式输出 48 kHz PCM16 音频）、LoRA 微调接口（单函数调用，含数据集校验）。要求 Python 3.10+ 与 CUDA GPU，权重约 5 GB。支持无转录参考音频的声音克隆；并发容量受 GPU 数限制，无批处理，服务无身份验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 库/HTTP/WebSocket 三种形态，逐句流式输出 48 kHz PCM16 音频
- 无参考转录的声音克隆，可维护可克隆音色池
- LoRA 微调入口，含数据集校验与训练清单记录
- 提供基准测量脚本（TTFB/RTF/VRAM）

## 适用场景

- 为土耳其语应用生成语音输出
- 用参考录音克隆特定说话人音色
- 自建数据对特定说话人或领域术语做 LoRA 微调
- 通过 HTTP/WS 接口向后端系统提供语音合成服务

## 场景标签

`语音合成` `微调` · 领域:内容生成

## 证据(README 行号)

> L11: - **Kütüphane:** `TurkishTTS().save("Merhaba dünya.", "out.wav")`
> L12: - **Servis:** HTTP ve WebSocket, cümle cümle akan 48 kHz PCM16 ses
> L22: |GPU|CUDA zorunlu. Model 2B parametre, upstream ~8 GB VRAM bildiriyor|

## 星数曲线

```mermaid
xychart-beta
    title "Boran-Sert/Turkish-TTS 星数(近 3 点)"
    x-axis ["2026-11-15", "2026-12-15", "2026-12-20"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-11-15 10 → 2026-12-20 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7ecd9dec58f5` · [字段定义](../../DATASET.md)*
