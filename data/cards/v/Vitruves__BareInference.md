# Vitruves/BareInference

⭐ 19 · C · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/Vitruves/BareInference) · 个人维护

**在 Apple Silicon 上运行语言模型的本地推理引擎**

用 ARM64 汇编与 Metal 编写的推理引擎，通过命令行读取 GGUF 模型文件生成回答（bare infere model.gguf "prompt"）。README 提供与 llama.cpp 在 MacBook Air M3（16 GiB）上的每秒 token 与加载时间对比数据，测试含 MoE 模型（如 Qwen3 30B-A3B、Qwen4 35B-A3B）及超出内存的模型，支持 --cpu/--gpu/--gcpu 运行模式。提供 install.sh 一键安装脚本，也可本地 make 编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ARM64 汇编与 Metal 实现的推理引擎，读取 GGUF 模型
- 提供 --cpu/--gpu/--gcpu 三种运行模式
- README 附与 llama.cpp 的速度与加载时间对比表格（含 MoE 模型）
- 提供 curl 安装脚本与 make 源码构建两种方式

## 适用场景

- 在 Apple Silicon Mac 上本地运行 GGUF 语言模型
- 运行超出统一内存大小的 MoE 模型
- 以命令行方式直接向模型提问

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Run language models on Apple Silicon, with an engine written in ARM64 assembly and Metal.
> L7: bare infere model.gguf "What is 2+2?"

## 星数曲线

```mermaid
xychart-beta
    title "Vitruves/BareInference 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 20
    line [5, 19, 19]
```

2026-12-28 5 → 2026-12-31 19（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `1f4e03ce80fa` · [字段定义](../../DATASET.md)*
