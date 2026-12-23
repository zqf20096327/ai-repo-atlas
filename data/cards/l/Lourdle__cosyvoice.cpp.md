# Lourdle/cosyvoice.cpp

⭐ 68 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Lourdle/cosyvoice.cpp) · 个人维护 · 中文 README

**CosyVoice TTS 的 C++/GGML 推理实现，供本地语音合成**

Python CosyVoice 推理管线（当前聚焦 CosyVoice3）的 C++/GGML 移植，为社区维护、非官方团队项目。提供核心推理库、CLI 工具、兼容 OpenAI Speech API 的服务器（含嵌入式 WebUI）与 GGUF 量化工具；支持 zero-shot、instruct、cross-lingual 三种模式与流式输出。后端覆盖 CPU/CUDA/Metal/Vulkan/SYCL（另有 OpenCL 记录为可用）。运行需另行获取匹配的 llama.cpp 发行版 GGML 库，FFmpeg/ICU 等系统库按构建变体自行安装；预编译产物有 glibc/SDK 版本下限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 CLI、OpenAI Speech 兼容服务器与嵌入式 WebUI 三种使用形式
- 支持 Q2_K 到 F16 的 GGUF 量化与流式低延迟输出
- 支持多推理后端：CPU、CUDA、Metal、Vulkan、SYCL、OpenCL
- 支持 prompt_speech 复用以跳过 ONNX 前端

## 适用场景

- 本地运行 CosyVoice3 进行文字转语音
- 通过 OpenAI Speech 兼容 API 给应用提供 TTS 接口
- 在无 Python 环境的设备上部署语音合成
- 对 GGUF 模型量化以降低内存占用

## 场景标签

`语音合成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L14: C++/GGML port of the Python CosyVoice inference pipeline, currently focused on **CosyVoice3**.
> L19: - A core C/C++ inference library (`cosyvoice`)
> L50: |**Multiple Backends**|CPU, CUDA, Metal, Vulkan, SYCL (see Backend Test Status)|

## 星数曲线

```mermaid
xychart-beta
    title "Lourdle/cosyvoice.cpp 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 60 --> 69
    line [61, 62, 63, 64, 65, 66, 67, 66, 68, 68]
```

2026-11-24 61 → 2026-12-23 68（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `70adff7470e3` · [字段定义](../../DATASET.md)*
