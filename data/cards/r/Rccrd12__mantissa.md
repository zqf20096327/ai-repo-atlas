# Rccrd12/mantissa

⭐ 37 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Rccrd12/mantissa) · 个人维护

**让 8 GB 显卡笔记本本地跑大 MoE 模型的 Windows 应用**

面向 Windows 用户的本地 LLM 推理与对话应用：自带推理引擎，用 GPU+RAM 分层方式在 8 GB 笔记本 GPU 上运行 Qwen4-35B-A3B、Mistral 5 Nano 等超过显存容量的 MoE GGUF 模型，README 给出与 llama.cpp 的速度和 KL 散度/困惑度对比数据。应用侧提供文件编辑（副本隔离）、沙箱终端、实时预览、权限分级，并通过 OpenAI/Anthropic 兼容接口（127.0.0.1:8080）供其他工具接入；不支持自身引擎的密集模型回落到自动下载的 llama.cpp 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研引擎将 MoE 的活跃部分留在 GPU、其余置于 RAM，直接运行下载的 GGUF
- 沙箱终端中模型自行写脚本、读报错、修正并重跑
- 文件以副本方式编辑，逐行展示改动， originals 先备份后回写
- 暴露 OpenAI/Anthropic 兼容 API，可从手机或其他设备访问

## 适用场景

- 在显存有限的笔记本上本地运行 35B–95B 级 MoE 模型写代码
- 让模型读写本地文件并执行脚本后查看结果
- 为本地编码 agent 提供 OpenAI 兼容的推理接口

## 场景标签

`推理引擎` `编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L57: Paste a Hugging Face address or pick a GGUF on your disk, fine-tunes included. What Mantissa's own engines don't ru
> L69: Open the same Mantissa from your phone, at home or away, with a PIN or a password. Coding agents and other programs
> L134: 3. Pick a model on the Models page and chat. Other apps reach it at `http://127.0.0.1:8080/v1` (OpenAI) or `/v1/me

## 星数曲线

```mermaid
xychart-beta
    title "Rccrd12/mantissa 星数(近 9 点)"
    x-axis ["2026-12-18", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1 --> 40
    line [4, 5, 4, 6, 7, 27, 35, 37, 37]
```

2026-12-18 4 → 2027-01-02 37（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `d23b90672ee6` · [字段定义](../../DATASET.md)*
