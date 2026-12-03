# tartmutex68/udio-ai-cuda

⭐ 184 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/tartmutex68/udio-ai-cuda) · 个人维护 · 中文 README

**Windows x64 便携式 AI 生成工作室整合包（CUDA/GGUF/FP8）**

自称 v2.4.5 的预配置自包含 Windows 10/11 (x64) 发行包，捆绑 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，宣称免全局 Python 环境冲突、免手动编译 C++ wheel。提供一键启动本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，内置便携模型与 LoRA 目录。安装方式为下载 .zip 离线压缩包解压运行，或使用门户页提供的安装命令；显存按 8–24 GB NVIDIA RTX 分档做内存卸载。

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

- 捆绑 CUDA 12.8/Triton/FlashAttention-2 的免编译便携环境
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF/FP8 量化支持 8–24GB 显存的低显存内存卸载
- 便携式 checkpoints/LoRA/workflow 目录结构

## 适用场景

- 在 Windows 上免环境配置直接运行生成工作流
- 低显存显卡上用量化模型做本地推理
- 通过 OpenAI 兼容 API 在本地调用生成服务

## 场景标签

`图像生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L3: **Udio AI — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**
> L13: **Udio AI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Trito
> L17: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "tartmutex68/udio-ai-cuda 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 183 --> 187
    line [186, 184]
```

2026-12-02 186 → 2026-12-03 184（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `9b275cac88ad` · [字段定义](../../DATASET.md)*
