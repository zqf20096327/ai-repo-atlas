# nika-open/nika

⭐ 103 · Rust · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/nika-open/nika) · [官网](https://nika.sh) · 组织维护

**开发者工具：把重复 AI 任务固化成可检查可验证的工作流文件**

Nika 把可重复的 AI 工作写进可读的 .nika 工作流文件：自然语言描述先编译为文件，运行前 nika check 在不调用模型的情况下报告步骤、所用模型与工具、可触达范围和成本上限，并对「读私有数据+摄入不可信内容+外发数据」组合（lethal trifecta）要求人工确认门。用户自选模型在本地或经 provider API 运行，每次运行留下哈希链式记录并用 nika trace verify 校验。提供单一 Rust 二进制的 CLI/TUI 与 TypeScript SDK，AGPL-3.0。限制：仅在工作目录内操作，Windows 需 WSL2，成本为目录估算而非实际账单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行前静态检查：步骤、权限、成本上限，不调用模型不花钱
- lethal trifecta 检测，命中即拒绝并要求人工门（nika:prompt）
- 每次运行生成哈希链记录，可签名并事后校验（trace verify）
- 单一 Rust 二进制 CLI/TUI + TypeScript SDK，支持本地模型运行

## 适用场景

- 把每周例会纪要提炼行动项这类重复 AI 任务固化为可版本化的文件
- 在 CI 中对 AI 步骤设预算上限与人工审批门
- 用本地模型跑含敏感数据的工作流，不留外部痕迹
- 事后审计某次 AI 运行实际用了哪些模型、工具和数据

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L35: tamper-evident record you can verify. One Rust binary with a terminal
> L284: Most open-ended requests need a model to write the workflow, and
> L297: (Ollama, llama.cpp, LM Studio, vLLM) work too: `nika catalog` lists them.

## 星数曲线

```mermaid
xychart-beta
    title "nika-open/nika 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-05"]
    y-axis "stars" 99 --> 104
    line [100, 101, 103]
```

2026-11-21 100 → 2026-12-05 103（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `37a1acafdf9e` · [字段定义](../../DATASET.md)*
