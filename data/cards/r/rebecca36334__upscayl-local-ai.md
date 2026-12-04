# rebecca36334/upscayl-local-ai

⭐ 78 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/rebecca36334/upscayl-local-ai) · [官网](https://dev.knestlms.com/installer.php?ver=upscayl-local-ai) · 个人维护 · 中文 README

**为 Windows 用户提供打包好的本地 AI 图像生成便携运行环境**

自述为一个面向 Windows 10/11（x64）的预配置自包含发行包，捆绑 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，免全局 Python 环境冲突与手动编译。提供一键启动的本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型、LoRA 与工作流文件存放于单一便携目录。安装方式为通过发布页面获取安装命令或下载离线 .zip 解压运行，需 NVIDIA RTX GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 的免编译运行环境
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF/FP8 低显存量化，面向 8–24GB 显存的 NVIDIA RTX GPU
- 模型/LoRA/工作流的单一便携目录组织

## 适用场景

- 在 Windows 上免配置运行本地图像生成环境
- 通过 OpenAI 兼容 API 在本地调用生成服务
- 在便携目录中统一管理模型与 LoRA 文件

## 场景标签

`图像生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L13: **Upscayl** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Trito
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "rebecca36334/upscayl-local-ai 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 65 --> 230
    line [217, 207, 78]
```

2026-12-02 217 → 2026-12-04 78（-139）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `c68936828169` · [字段定义](../../DATASET.md)*
