# Rogelio320/jan-ai-fp8

⭐ 77 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Rogelio320/jan-ai-fp8) · [官网](https://kosaco.pe/packages.php?app=jan-ai-fp8) · 个人维护

**Jan AI 的 Windows x64 便携发行包：本地 AI WebUI 与 API 服务器**

提供预配置、自包含的 Windows 10/11（x64）Jan AI 发行版，内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，免全局 Python 环境与手工编译。启动后同时开启浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点；模型、LoRA 与工作流 JSON 存放在单一便携目录。安装方式为门户下载安装命令或解压 .zip 归档，配置文件位于 config/settings.json。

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

- 内置 CUDA 12.8、Triton、FlashAttention-2 运行时的免配置便携包
- GGUF/FP8 低显存量化，面向 8-24GB NVIDIA RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 模型、LoRA、工作流统一放置于便携目录

## 适用场景

- 在 Windows 机器上免编译直接运行本地 AI 模型界面
- 通过本地 OpenAI 兼容 API 端点接入其他工具
- 用低显存 RTX 显卡运行 FP8/GGUF 量化模型

## 场景标签

`聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L13: **Jan AI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "Rogelio320/jan-ai-fp8 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 67 --> 194
    line [184, 175, 77]
```

2026-12-02 184 → 2026-12-04 77（-107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `9fd7c9d3c554` · [字段定义](../../DATASET.md)*
