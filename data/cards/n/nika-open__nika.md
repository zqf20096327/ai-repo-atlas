# nika-open/nika

⭐ 106 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/nika-open/nika) · [官网](https://nika.sh) · 组织维护

**把重复的 AI 工作保存为可检查、可运行、可验证的 .nika 文件**

Nika 将用户口述的重复性 AI 任务编译为可读的 .nika 工作流文件。运行前 nika check 静态检查工作流的行为、模型/工具使用与成本上限，并在检测到私读+不可信入口+外发的三重组合时要求人工确认；运行时可选择本地模型或 API 提供商；每次运行留下哈希链记录，可用 nika trace verify 校验。Rust 单二进制提供 CLI/TUI，另有 TypeScript SDK；仅工作目录内生效，Windows 需 WSL2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行前静态检查：行为、许可范围与成本预估，不调用模型
- lethal trifecta 检测与人工确认门（human gate）
- 每次运行生成哈希链记录并支持签名与验证
- 支持本地引擎（Ollama、llama.cpp、LM Studio、vLLM）与 API 提供商

## 适用场景

- 把每周重复的会议纪要提取等 AI 任务固化成文件保存与复用
- 在本地模型上运行工作流，数据不出机器
- CI 中对含外发步骤的 AI 工作流强制人工审批
- 运行后审计 AI 工作流实际做了什么

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: Nika turns repeatable AI work into a small file you keep. Say what you
> L33: person first. You run it when you decide, with the model you choose, on
> L36: Session and a command line, plus a TypeScript SDK for your applications;

## 星数曲线

```mermaid
xychart-beta
    title "nika-open/nika 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 100 --> 107
    line [101, 103, 102, 103, 104, 105, 106, 106]
```

2026-12-03 101 → 2027-01-01 106（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `64120595d959` · [字段定义](../../DATASET.md)*
