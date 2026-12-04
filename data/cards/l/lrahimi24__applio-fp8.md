# lrahimi24/applio-fp8

⭐ 106 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/lrahimi24/applio-fp8) · [官网](https://wiredevelop.pt/x64-hub.php?node=applio-fp8) · 个人维护 · 中文 README

**Windows 便携式 AI 推理工作室发行包：解压即用免装 Python**

面向 Windows 10/11 x64 用户的自包含发行包：预捆绑 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，提供便携模型与 LoRA 目录管理，一键启动本地 WebUI（127.0.0.1:7860）和 OpenAI 兼容 API 端点。安装方式为 Release 页面的 setup 命令或下载独立 .zip 解压运行，vcruntime140.dll 已捆绑，无全局 Python 环境冲突或 C++ wheel 编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预捆绑 CUDA 12.8、Triton 与 FlashAttention-2 的免编译便携环境
- GGUF/FP8 低显存量化，适配 8GB–24GB NVIDIA RTX GPU
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携目录统一管理 checkpoints、LoRA 与 workflow JSON

## 适用场景

- 在 Windows 上免配置 Python 环境直接运行 FP8/GGUF 量化推理
- 低显存 RTX 显卡上做模型生成的显存卸载优化
- 本地起一个 OpenAI 兼容 API 端点供其他程序调用

## 场景标签

`图像生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L13: **Applio** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton
> L21: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "lrahimi24/applio-fp8 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 84 --> 353
    line [331, 315, 106]
```

2026-12-02 331 → 2026-12-04 106（-225）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `7e34fe78b83b` · [字段定义](../../DATASET.md)*
