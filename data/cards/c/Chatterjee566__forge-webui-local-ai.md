# Chatterjee566/forge-webui-local-ai

⭐ 170 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Chatterjee566/forge-webui-local-ai) · 个人维护 · 中文 README

**Windows 本地 AI 生成便携包：开箱运行 Forge WebUI 图像生成环境**

面向 Windows 10/11 x64 的预配置独立发行版，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，宣称无需全局 Python 环境或手动编译即可启动。提供浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，支持低显存 GPU 的显存卸载。安装方式为发布页的安装命令或下载 zip 离线解压；README 无源码构建、无依赖清单说明，且仓库结构中可见内容仅 README 与 LICENSE。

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

- 预捆绑 CUDA 12.8 / Triton / FlashAttention-2，无需全局 Python 环境与手动 C++ 编译
- 支持 GGUF 与 FP8 量化及 8–24GB 显存的显存卸载
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式模型与 LoRA 目录，单文件夹组织 checkpoints/LoRAs/workflow

## 适用场景

- 在 Windows 上离线本地运行 Stable Diffusion 图像生成环境
- 低显存 NVIDIA GPU 上以量化方式运行模型
- 通过 OpenAI 兼容 API 端点在本地调用生成服务

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **Forge WebUI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, T
> L21: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "Chatterjee566/forge-webui-local-ai 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 169 --> 182
    line [181, 170]
```

2026-12-02 181 → 2026-12-03 170（-11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `2f561b7917fb` · [字段定义](../../DATASET.md)*
