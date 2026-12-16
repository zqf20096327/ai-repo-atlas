# mozophe/ComfyUI-Qwen-Image-2.1-PromptEnhancer-MTP

⭐ 33 · Python · MIT · 推送 2026-11-21 · [GitHub](https://github.com/mozophe/ComfyUI-Qwen-Image-2.1-PromptEnhancer-MTP) · 个人维护

**ComfyUI 节点：Qwen-Image 2.1 官方提示词增强器**

为 ComfyUI 提供两个自定义节点（Loader 与 Prompt Enhancer），运行 Qwen-Image 2.1 官方提示词增强模型：输入简短想法或编辑指令，生成适合该图像模型的详细提示词。提供两种后端：llama.cpp 以独立 llama-server 进程运行（限 NVIDIA GPU，速度较快），ComfyUI 内置文本生成路径（默认，兼容任意受支持 GPU）；两者均支持 MTP 多 token 预测解码。模型与 llama-server 首次使用时自动下载，支持最多 10 张输入图编辑、显存卸载、kv_cache 量化等选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双后端：llama.cpp 独立进程（NVIDIA）或 ComfyUI 内置运行
- 两后端均支持 MTP 多 token 预测加速解码
- 首次使用自动下载模型与 llama-server，支持断点续传
- 多图编辑最多 10 张输入，输出与模型推理分离

## 适用场景

- 为 Qwen-Image 2.1 文生图工作流自动扩写简短提示词
- 图像编辑工作流中根据指令与参考图生成编辑提示词
- 在 ComfyUI 中以更快速度运行官方提示词增强模型

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L1: # ComfyUI Qwen-Image 2.1 Prompt Enhancer (MTP)
> L19: Qwen-Image 2.1 works best with long, detailed prompts. Its official prompt enhancer (PE) writes them for you: give 
> L23: - **llama.cpp**: for NVIDIA GPUs. It runs the PE in a separate llama-server process with MTP, at about **2×** (text

## 星数曲线

```mermaid
xychart-beta
    title "mozophe/ComfyUI-Qwen-Image-2.1-PromptEnhancer-MTP 星数(近 6 点)"
    x-axis ["2026-11-17", "2026-11-21", "2026-11-30", "2026-12-04", "2026-12-15", "2026-12-16"]
    y-axis "stars" 28 --> 34
    line [29, 30, 31, 32, 33, 33]
```

2026-11-17 29 → 2026-12-16 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `37ad52cd3a45` · [字段定义](../../DATASET.md)*
