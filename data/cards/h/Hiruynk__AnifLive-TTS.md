# Hiruynk/AnifLive-TTS

⭐ 70 · Python · NOASSERTION · 推送 2026-11-16 · [GitHub](https://github.com/Hiruynk/AnifLive-TTS) · [官网](http://demo.aniflive-tts-studio.diurnoctra.com) · 个人维护 · 中文 README

**自托管低延迟多语言声音克隆 TTS 运行时**

以 GPT-SoVITS 为基础重写推理内部实现的 TTS 运行时：支持 v2ProPlus 与 v5Turbo 两种模型，全部九个神经阶段经 TensorRT 执行（Apple Silicon 用 Rust/MLX/Metal），输出五语言（中/粤/英/日/韩），提供 GPT-SoVITS flat 与 OpenAI 兼容两种适配器，完整 WAV 与 PCM16 流式共享同一运行时。自定义 GPT/SoVITS 检查点与参考音频可打包为独立声音配置。带五语言 WebUI、基准测试脚本与质量门校验；模型与引擎需在启动前准备，serve 热路径完全离线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- v2ProPlus 九个神经阶段使用 TensorRT execute_async_v3()，v5Turbo 另支持 Apple Silicon 原生路径
- OpenAI 兼容适配器与 GPT-SoVITS flat 适配器，PCM16 流式与完整 WAV 共享一个运行时
- 一条命令完成 ONNX 导出、FP16 转换、引擎构建与包发布
- 本地五语言 WebUI 提供模型切换、流式播放与实时延迟指标

## 适用场景

- 自托管低延迟语音合成服务，接入 OpenAI 兼容接口
- 为虚拟主播/角色配音打包多语言声音克隆配置
- 复现和对比 TTS 首包延迟与 RTF 基准测试

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: **A self-hosted, low-latency, high-quality multilingual voice-cloning TTS runtime**
> L20: I therefore chose GPT-SoVITS as the foundation, reworked its inference internals, and made **low latency** and **hi
> L28: - Putonghua/Mandarin (`zh`), Cantonese (`yue`), English (`en`), Japanese (`ja`), and Korean (`ko`), plus GPT-SoVITS

## 星数曲线

```mermaid
xychart-beta
    title "Hiruynk/AnifLive-TTS 星数(近 23 点)"
    x-axis ["2026-10-26", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 9 --> 75
    line [14, 21, 24, 28, 31, 36, 45, 47, 49, 52, 53, 54, 56, 58, 59, 62, 63, 65, 66, 67, 69, 70, 70]
```

2026-10-26 14 → 2026-11-29 70（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `96da247d4808` · [字段定义](../../DATASET.md)*
