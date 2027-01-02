# DeVenLucaz/llamdrop

⭐ 19 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/DeVenLucaz/llamdrop) · [官网](https://devenlucaz.github.io/DevLuz/llamdrop/) · 个人维护

**面向低端设备的一键运行本地 AI 模型工具**

在 Android（Termux）、Linux、树莓派等受限硬件上运行本地 GGUF 模型的 TUI 工具。自动读取芯片、RAM/swap/zram、GPU 等硬件信息并分 5 档分类，按档位过滤模型、自动选择量化等级与推理后端（llama.cpp 各构建或 Ollama），下载后本地推理。提供 26 个精选开放权重模型目录、HuggingFace 实时搜索、下载断点续传、RAM 感知的上下文裁剪、doctor 自诊断修复。核心运行时仅用 Python 3.10+ 标准库。macOS 与原生 Windows 已在 v0.10.0 移除支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 安装:github 包 `release-assets` 月下载无数据

## 能力要点

- 自动硬件探测与 5 档分类（Micro 至 High），按档位过滤模型并自动选量化
- 后端自动选择：llama.cpp 的 CUDA/ROCm/Vulkan/IPEX-LLM/CPU 构建或本地 Ollama
- 26 个精选开放权重模型目录 + HuggingFace 实时搜索与直链下载
- doctor 自诊断与 [F] 自动修复，RAM 条与电池监控

## 适用场景

- 在 Android 手机上通过 Termux 无 PC 运行本地 AI 模型
- 给旧笔记本或树莓派配置本地 AI 工作流
- 按 RAM 自动挑选能跑得动的量化模型并下载

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: It **reads your hardware automatically**, detects your exact chip, RAM, swap/zram, GPU, and platform, then filters 
> L59: - 🧠 **Backend auto-selection** — picks the right backend for each platform/GPU (`llama-cpp` Termux pkg on Android, 

## 星数曲线

```mermaid
xychart-beta
    title "DeVenLucaz/llamdrop 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 20
    line [14, 15, 16, 17, 18, 19, 19]
```

2026-12-03 14 → 2027-01-02 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a0aa77afcb07` · [字段定义](../../DATASET.md)*
