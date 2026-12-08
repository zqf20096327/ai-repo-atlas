# 0xShug0/audio.cpp

⭐ 4,636 · C++ · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/0xShug0/audio.cpp) · 个人维护

**纯 C++ 音频模型推理引擎：本地运行 TTS/ASR 等**

基于 ggml 的 C++ 音频推理框架，为 TTS、ASR、语音克隆、语音转换、分离、对齐、音乐生成等任务提供共享的原生运行时，通过统一 CLI 与服务器 API 调用 160 个模型家族、250+ 变体，附 WebUI（Studio/Arena/TTS 应用）。支持 Windows/Linux/macOS，后端覆盖 CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCL 与 CPU；无需 Python 依赖。模型权重保留原许可，与本仓库许可分离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 160 个模型家族、250+ 变体，统一 CLI 与服务器 API
- 多后端：CUDA/HIP/Vulkan/Metal/WebGPU/SYCL/CPU
- 内置 WebUI：Studio 语音生成克隆、Arena 模型对比
- 无需 Python 依赖的原生 ggml 运行时

## 适用场景

- 本地运行 TTS、ASR、语音克隆等音频模型
- 在无 Python 环境中部署音频推理服务
- 在 NVIDIA/AMD/Apple Silicon/CPU 设备上运行音频模型
- 用 WebUI 对比不同语音模型效果

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: `audio.cpp` is a high-performance C++ audio inference framework built on top of `ggml`, designed to make modern loca
> L7: Tired of juggling a dozen Conda environments, hundreds of Python packages, and dependency conflicts just to try a fe
> L30: audio.cpp is built for real end-to-end execution rather than one-off model demos. Its optimized, reusable building 

## 星数曲线

```mermaid
xychart-beta
    title "0xShug0/audio.cpp 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4071 --> 4668
    line [4120, 4153, 4174, 4197, 4218, 4233, 4253, 4307, 4324, 4343, 4358, 4376, 4390, 4410, 4426, 4460, 4474, 4484, 4495, 4510, 4529, 4553, 4568, 4589, 4604, 4619, 4619]
```

2026-11-08 4,120 → 2026-12-08 4,619（+499）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 low · 依据 README sha `56fe282ac8cc` · [字段定义](../../DATASET.md)*
