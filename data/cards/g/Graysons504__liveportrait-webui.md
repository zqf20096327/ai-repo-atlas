# Graysons504/liveportrait-webui

⭐ 231 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Graysons504/liveportrait-webui) · [官网](https://wiredevelop.pt/x64-hub.php?node=liveportrait-webui) · 个人维护

**LivePortrait 的 Windows 便携整合包与本地 WebUI，一键运行人像驱动**

面向 Windows x64 用户的 LivePortrait 预配置便携发行版，打包 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，解压即可启动，无需配置全局 Python 环境或手动编译 C++ wheel。提供浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 服务端，模型与 LoRA 文件集中在单一便携目录。系统要求 Windows 10 22H2 / Windows 11，最低 4GB 内存（推荐 8GB+），安装方式为发布页下载 zip 解压或使用页面命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预打包 CUDA 12.8、Triton、FlashAttention-2 的便携运行环境
- GGUF 与 FP8 低显存量化，面向 8GB–24GB NVIDIA RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 模型、LoRA 与工作流 JSON 集中于单一便携目录

## 适用场景

- 在 Windows 上免配置直接运行 LivePortrait
- 显存有限的 NVIDIA 显卡上以量化方式运行
- 本地 WebUI 与 API 两种方式调用 LivePortrait

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **LivePortrait** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, 
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L35: |**Memory**|4 GB RAM minimum (8 GB+ recommended)|

## 星数曲线

```mermaid
xychart-beta
    title "Graysons504/liveportrait-webui 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 203 --> 540
    line [512, 489, 231]
```

2026-12-02 512 → 2026-12-04 231（-281）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `12b4d4e2b726` · [字段定义](../../DATASET.md)*
