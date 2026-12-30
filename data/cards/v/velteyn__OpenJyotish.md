# velteyn/OpenJyotish

⭐ 13 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/velteyn/OpenJyotish) · 个人维护

**开源吠陀占星工具包，含本地 LLM 图表解读**

跨平台吠陀占星软件，提供 CLI（57 个命令）、PyQt6 GUI、终端 TUI 三种形态。计算引擎覆盖 23 种分盘、32 种 dasa 系统、200+ yoga、Shadbala 力量计算、KP 模式等；AI 部分通过本地 LLM（LM Studio/Ollama）生成图表解读，带教科书 RAG 引用与逐条机械校验，输出 32 节 JSON API 供 AI agent 调用。Windows/macOS 提供免 Python 安装包，全平台可从源码运行，需 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 57 个 CLI 命令覆盖星盘、dasa、行运、合婚、择时等占星计算
- 本地 LLM 图表解读，RAG 引用教科书并机械校验答案
- 32 节 JSON API 供 AI agent 管道调用
- 发布随附领域 LoRA 适配器（仅辅助措辞）

## 适用场景

- 计算与查看吠陀占星命盘、行运与分盘
- 用本地模型生成带出处的图表解读
- 通过 JSON API 把占星计算接入 AI agent

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L4: **CLI** + **GUI** (PyQt6) + **TUI** (terminal). AI-powered readings via local LLMs.
> L209: |`ai`|LLM chart reading (Ollama/LM Studio/Unsloth)|
> L245: Local LLM (Ollama/LM Studio/Unsloth) · RAG pipeline with textbook citations ·

## 星数曲线

```mermaid
xychart-beta
    title "velteyn/OpenJyotish 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-05 10 → 2026-12-30 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e821bbaff2e8` · [字段定义](../../DATASET.md)*
