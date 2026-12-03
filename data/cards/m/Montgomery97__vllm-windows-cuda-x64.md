# Montgomery97/vllm-windows-cuda-x64

⭐ 160 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Montgomery97/vllm-windows-cuda-x64) · 个人维护

**vLLM 的 Windows x64 CUDA/FP8 便携版整合包**

将 vLLM 以免安装的 Windows 10/11 x64 便携发行包形式提供，内置 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，启动时无需全局 Python 环境或手动编译 C++ wheel。提供一键启动的本地浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型与 LoRA 文件存放于独立便携目录。安装方式为从发布页下载 zip 解压或执行安装命令；面向希望在 Windows 本地运行推理服务的用户。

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

- 免安装便携包，内置 CUDA 12.8 与 Triton
- 支持 GGUF 与 FP8 低显存量化（8–24GB RTX 显卡）
- 一键启动本地 WebUI 与 OpenAI 兼容 API 服务
- 模型、LoRA 与工作流文件集中于便携目录

## 适用场景

- 在 Windows 10/11 本地部署 vLLM 推理服务
- 提供 OpenAI 兼容 API 端点给本地应用调用
- 在消费级 RTX 显卡上运行 FP8/GGUF 量化模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **vLLM Windows** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, 
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "Montgomery97/vllm-windows-cuda-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 159 --> 169
    line [168, 160]
```

2026-12-02 168 → 2026-12-03 160（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `acf7d7f89187` · [字段定义](../../DATASET.md)*
