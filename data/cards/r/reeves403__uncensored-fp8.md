# reeves403/uncensored-fp8

⭐ 66 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/reeves403/uncensored-fp8) · [官网](https://bamalsolutionsllc.com/dl-center.php?item=uncensored-fp8) · 个人维护

**Windows 便携版本地模型运行环境：免编译运行 GGUF/FP8 模型**

一个预配置、自包含的 Windows 10/11 x64 分发包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，解压即可启动，无需全局 Python 环境。提供便携式模型与 LoRA 目录管理、一键启动浏览器 WebUI 与 OpenAI 兼容 API 端点，针对 8-24GB 显存的 NVIDIA RTX GPU 做低显存量化与内存卸载。通过 Release 页面的安装命令或离线 zip 归档获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 运行时，解压即用
- GGUF 与 FP8 低显存量化，支持 8/12/16/24GB NVIDIA RTX GPU
- 一键启动本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点
- 便携式目录统一管理 checkpoints、LoRA 与 workflow JSON

## 适用场景

- 在无 Python 环境冲突的 Windows 上本地运行量化模型
- 低显存 GPU 上加载 GGUF/FP8 量化模型
- 本地启动 WebUI 与 OpenAI 兼容 API 供其他工具调用

## 场景标签

`推理引擎` `模型量化` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **Local Studio** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, 
> L21: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "reeves403/uncensored-fp8 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 53 --> 210
    line [197, 192, 66]
```

2026-12-02 197 → 2026-12-04 66（-131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `95929d4f10ce` · [字段定义](../../DATASET.md)*
