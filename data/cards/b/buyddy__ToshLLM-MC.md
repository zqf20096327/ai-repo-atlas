# buyddy/ToshLLM-MC

⭐ 3 · Swift · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/buyddy/ToshLLM-MC) · 个人维护

**为 Intel Mac 提供 CUDA 与多引擎自动选择的本地 AI 应用**

面向 Intel Mac 用户的本地 AI 桌面应用（Intel x86_64 DMG，需 macOS 14+），通过 intel-mac-cuda 驱动与固件服务接入 NVIDIA CUDA GPU，并按模型自动选择已安装的 LLM 引擎（QEmac、PolyStrata-mc、llama-mc，即 llama.cpp 的 CUDA/Metal 构建）。应用内置 stable-diffusion.cpp（sd-cli）图像/视频生成与 Whisper.cpp 转写/听写，支持在 llama.cpp 中混用 NVIDIA CUDA 与 AMD Metal 设备。LLM 引擎需从各项目 Releases 单独下载安装，应用内更新关闭，需从项目 Releases 获取更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 intel-mac-cuda 驱动与固件服务在 Intel Mac 上使用 NVIDIA CUDA GPU
- 动态引擎加载器按模型自动选择 QEmac、PolyStrata-mc 或 llama-mc（llama.cpp）
- 内置 stable-diffusion.cpp 与 Whisper.cpp，支持 CUDA 与 Metal 后端
- 支持在 llama.cpp 中混用 NVIDIA CUDA 与 AMD Metal 卡（--split-mode layer）

## 适用场景

- 在 Intel Mac 上用外接 NVIDIA GPU 运行本地 LLM
- 本地生成图像视频并做 Whisper 转写和听写
- 按模型自动匹配最合适的本地推理引擎
- 同时使用 NVIDIA 和 AMD 显卡分担推理负载

## 场景标签

`图像生成` `视频生成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L3: ToshLLM MC is supporting CUDA and multiple engines for running local AI on Intel Macs now!
> L6: - **Automatic LLM engine selection.** The app chooses among installed QEmac, PolyStrata-mc, and llama-mc (llama.cpp)
> L21: |Local LLM inference|The dynamic engine loader, which starts llama-mc (the CUDA and Metal build of llama.cpp), Poly

## 星数曲线

```mermaid
xychart-beta
    title "buyddy/ToshLLM-MC 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b893456518f4` · [字段定义](../../DATASET.md)*
