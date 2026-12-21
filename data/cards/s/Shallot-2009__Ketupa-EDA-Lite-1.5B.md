# Shallot-2009/Ketupa-EDA-Lite-1.5B

⭐ 3 · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Shallot-2009/Ketupa-EDA-Lite-1.5B) · [官网](https://asen-tech.com) · 个人维护 · 中文 README

**面向 EDA 工程师的 1.5B 开源权重助手，可独立对话或作参谋**

基于 Qwen2.5-1.5B-Instruct 微调的开源权重模型，面向 EDA（电子设计自动化）场景：起草 CIR 网表、梳理工程结构与参数、解释差分阻抗/S 参数/TDR 等信号完整性概念、给出布局检查与仿真准备清单。以 4 个分片 GGUF 文件分发（合计约 3.09 GB），通过 llama.cpp 运行，支持独立对话或以 OpenAI 兼容接口作为其他智能体的只读参谋；模型输出仅为建议与草稿，执行与校验由调用侧负责，运行仿真需另行安装工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Qwen2.5-1.5B-Instruct 微调，开源权重（Apache-2.0）
- 以分片 GGUF 分发，llama.cpp 自动加载，无需模型 Key
- 提供 llama-server OpenAI 兼容接口及 Python 示例调用

## 适用场景

- 起草和梳理 CIR 网表与工程参数
- 查询信号完整性/电源完整性概念与仿真准备清单
- 作为其他智能体的只读顾问返回建议与待核实项

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: Ketupa-EDA-Lite-1.5B 是由 **hongbo.li** 定制的 EDA 助手，基于 Qwen2.5-1.5B-Instruct 微调。可以在自己的电脑上独立对话，也可以作为其他智能体的只读参谋。
> L30: llama-cli -m Ketupa-EDA-Lite-1.5B-F16-00001-of-00004.gguf -cnv -c 4096 -n 512
> L33: **接入参谋**：在本机启动 OpenAI 兼容接口。

## 星数曲线

```mermaid
xychart-beta
    title "Shallot-2009/Ketupa-EDA-Lite-1.5B 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7b355b748028` · [字段定义](../../DATASET.md)*
