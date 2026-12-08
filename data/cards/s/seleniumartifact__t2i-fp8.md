# seleniumartifact/t2i-fp8

⭐ 3 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/seleniumartifact/t2i-fp8) · 个人维护

**Windows x64 便携版文生图本地运行环境，免配置直接启动**

T2I 是一个面向 Windows 10/11 x64 的预配置便携发行包，捆绑 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，宣称无需全局 Python 环境或手动编译 C++ wheel 即可直接启动。提供本地浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，内置便携式模型与 LoRA 目录组织 checkpoint 与 workflow JSON。支持 8–24GB 显存的 NVIDIA RTX GPU。安装方式为从 Release 页下载 .zip 解压运行。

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

- 预捆绑 CUDA 12.8 与 Triton 的免安装便携环境
- FlashAttention-2 与 SageAttention 加速内核
- GGUF/FP8 低显存量化，面向 8–24GB RTX GPU
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点

## 适用场景

- 在 Windows 本地运行文生图模型而无需配置 Python 环境
- 低显存 GPU 上以 FP8/GGUF 量化方式运行生成模型
- 通过本地 API 端点接入其他工具

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **T2I — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**
> L13: **T2I** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, F
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "seleniumartifact/t2i-fp8 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 313
    line [285, 280, 123, 18, 3, 3]
```

2026-12-02 285 → 2026-12-08 3（-282）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `cf4f28c63667` · [字段定义](../../DATASET.md)*
