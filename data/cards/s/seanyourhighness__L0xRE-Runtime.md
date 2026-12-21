# seanyourhighness/L0xRE-Runtime

⭐ 53 · Cuda · 推送 2026-12-15 · [GitHub](https://github.com/seanyourhighness/L0xRE-Runtime) · [官网](https://github.com/seanyourhighness/L0xRE-Runtime/releases/latest) · 个人维护

**在 RTX 30/40/50 GPU 本地运行 Inkling/Qwen4 模型的运行时**

面向本地部署的模型运行时：通过引导式安装器选择 Windows/Linux 构建，校验模型文件并创建快捷方式，启动 OpenAI 兼容的本地服务器。提供 Inkling 与 Qwen4 两类模型的 512K 与 1M 上下文档位、DFlash2 投机解码、可选视觉能力，内置 WebUI，并给出 RTX 3060/4090/5090 上的性能基准数据。要求 12 GB 以上 VRAM 与 CUDA 13.3 兼容驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容本地 API 服务器（http://127.0.0.1:8080/v1）
- 512K 与 1M 上下文档位，两类上下文共享同一模型文件
- DFlash2 投机解码与可选视觉能力
- Windows/Linux 安装脚本与 WSL2 覆盖

## 适用场景

- 在没有云服务的本地 GPU 上运行大模型推理
- 为本机应用接入 OpenAI 兼容的本地 API
- 在 12 GB 显存的消费级显卡上运行长上下文模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Run **Inkling** or **Qwen4** on your own NVIDIA RTX GPU. The guided installer selects a Windows or Linux build, veri
> L49: Leave the launcher running. Once the model loads, open the built-in WebUI at http://127.0.0.1:8080/ (pass `-- --no-

## 星数曲线

```mermaid
xychart-beta
    title "seanyourhighness/L0xRE-Runtime 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 47 --> 54
    line [48, 51, 52, 53, 53]
```

2026-12-14 48 → 2026-12-21 53（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9e3585572147` · [字段定义](../../DATASET.md)*
