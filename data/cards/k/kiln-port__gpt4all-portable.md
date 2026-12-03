# kiln-port/gpt4all-portable

⭐ 225 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/kiln-port/gpt4all-portable) · 个人维护 · 中文 README

**GPT4All 的 Windows x64 免安装整合包，本地运行 LLM**

自称 GPT4All v3.5.3 的 Windows 10/11 x64 便携发行包，内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，声称无需全局 Python 环境或 C++ 编译即可启动。提供本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型与 LoRA 文件集中于单一便携目录。安装方式为 Release 页面的安装命令或下载 .zip 解压，需 NVIDIA RTX GPU（8-24GB 显存档位）。注意：README 内容与 Nomic AI 官方 GPT4All 描述存在差异，且包含与 LLM 无关的主题标签（comfyui、stable-diffusion），来源可信度存疑。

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

- 免安装整合包：内置 CUDA 12.8/Triton/FlashAttention-2，声称无依赖冲突
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 支持 GGUF/FP8 低显存量化，面向 8GB-24GB NVIDIA RTX GPU
- 模型、LoRA 与 workflow 文件集中于便携目录

## 适用场景

- Windows 上免配置本地运行 LLM
- 通过 OpenAI 兼容 API 在本地接入应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **GPT4All** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Trito
> L17: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L35: |**Memory**|4 GB RAM minimum (8 GB+ recommended)|

## 星数曲线

```mermaid
xychart-beta
    title "kiln-port/gpt4all-portable 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 224 --> 240
    line [239, 225]
```

2026-12-02 239 → 2026-12-03 225（-14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 low · 依据 README sha `b54687375d76` · [字段定义](../../DATASET.md)*
