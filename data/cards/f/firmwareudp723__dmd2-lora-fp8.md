# firmwareudp723/dmd2-lora-fp8

⭐ 177 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/firmwareudp723/dmd2-lora-fp8) · 个人维护 · 中文 README

**Windows 便携分发包：预配置运行 DMD2 LoRA 图像生成**

面向 Windows 10/11 x64 的自包含预配置分发，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，无需全局 Python 环境或手动编译 C++ wheel。提供便携式模型与 LoRA 目录、一键启动的本地 WebUI（127.0.0.1:7860）及 OpenAI 兼容 API 端点。安装方式为门户页 setup 命令或下载离线 zip 解压运行；README 未包含源码构建说明，最低内存 4 GB。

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

- 捆绑 CUDA 12.8/Triton/FlashAttention-2 的免编译便携环境
- GGUF 与 FP8 低显存量化，面向 8–24GB NVIDIA RTX GPU
- 一键启动浏览器 Studio 与 OpenAI 兼容 API 端点
- 便携目录统一存放 checkpoints、LoRA 与 workflow JSON

## 适用场景

- 在 Windows 上免配置环境运行 DMD2 LoRA 生成
- 低显存 GPU 上以 GGUF/FP8 量化运行模型
- 本地 WebUI 加 API 端点的工作流集成

## 场景标签

`图像生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L13: **DMD2 LoRA** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Tri
> L21: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "firmwareudp723/dmd2-lora-fp8 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 176 --> 183
    line [182, 177]
```

2026-12-02 182 → 2026-12-03 177（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `47629d0cf752` · [字段定义](../../DATASET.md)*
