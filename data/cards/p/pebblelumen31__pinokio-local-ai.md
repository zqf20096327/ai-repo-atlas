# pebblelumen31/pinokio-local-ai

⭐ 186 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/pebblelumen31/pinokio-local-ai) · 个人维护 · 中文 README

**Windows x64 本地 AI 便携整合包：免环境冲突运行生成式模型**

一个面向 Windows 10/11 x64 的预配置便携发行包，内置 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，宣称免全局 Python 环境冲突、免手动编译 C++ wheel。启动本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，提供 checkpoint、LoRA 与 workflow JSON 的便携目录管理，按 8/12/16/24GB 显存的 NVIDIA RTX GPU 给出量化显存卸载方案。安装方式为下载页安装命令或离线 zip 解压。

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

- 预装 CUDA 12.8/Triton/GGUF/FP8 量化运行时的便携包
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- FlashAttention-2/SageAttention 加速内核
- 面向 8-24GB 显存 RTX GPU 的低显存量化卸载

## 适用场景

- 在 Windows 上免配置直接运行本地生成式模型
- 低显存 GPU 上以 GGUF/FP8 量化方式运行模型
- 集中管理 checkpoint、LoRA 与 workflow 文件

## 场景标签

`图像生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L13: **Pinokio** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Trito
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "pebblelumen31/pinokio-local-ai 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 185 --> 195
    line [194, 186]
```

2026-12-02 194 → 2026-12-03 186（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `e5a3e2c4058c` · [字段定义](../../DATASET.md)*
