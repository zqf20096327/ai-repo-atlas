# herongcc/kohya-ss-gui-local-ai-win64

⭐ 244 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/herongcc/kohya-ss-gui-local-ai-win64) · 个人维护 · 中文 README

**Windows x64 便携版 Kohya SS GUI， bundled CUDA/GGUF 运行时用于本地模型训练与管理**

预配置的 Windows 10/11 x64 自包含发行版，打包 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，直接启动，无需全局 Python 环境。提供本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，以单一便携目录组织 checkpoints、LoRA 与 workflow JSON；针对 8/12/16/24GB NVIDIA RTX 显卡做低显存量化与内存卸载。安装方式为发布页 setup 命令或离线 .zip 解压；依赖 Visual C++ Redistributable（README 称 vcruntime140.dll 已捆绑）。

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

- 捆绑 CUDA 12.8 / Triton / FlashAttention-2 / GGUF-FP8 运行时，免手动编译 C++ wheel
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF 与 FP8 量化针对 8–24GB NVIDIA RTX 显卡做内存卸载
- 便携目录集中管理 checkpoints、LoRA 与 workflow JSON

## 适用场景

- 在 Windows 上无需配置 Python 环境直接运行 Kohya SS GUI
- 低显存显卡上使用 GGUF/FP8 量化运行
- 集中管理 LoRA 与 checkpoint 文件夹

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L13: **Kohya SS GUI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, 
> L17: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L67: `download kohya ss gui full version x64` · `kohya` · `baixar kohya ss gui portable x64` · `kohya ss gui Windows 11 

## 星数曲线

```mermaid
xychart-beta
    title "herongcc/kohya-ss-gui-local-ai-win64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 243 --> 255
    line [254, 244]
```

2026-12-02 254 → 2026-12-03 244（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `fcd480d8920b` · [字段定义](../../DATASET.md)*
