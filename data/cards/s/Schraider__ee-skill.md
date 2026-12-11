# Schraider/ee-skill

⭐ 3 · Python · 推送 2026-10-29 · [GitHub](https://github.com/Schraider/ee-skill) · 个人维护

**把本地/云端 LLM 变成电子工程师助手的系统提示词**

由一组提示词文件构成的技能：system_prompt.md 定义主提示，另有 Cursor 规则、Ollama Modelfile、Claude Code 与 Codex 指令文件，覆盖硬件设计、嵌入式固件、电源电子、PCB 布局与调试流程。机制上通过提示词约束模型考虑元件非理想参数、20% 降额裕量、保护电路、MISRA 风格 C 编码与结构化调试方法，并可生成 Proteus ISIS-ARES 兼容的网表与布局策略。使用方式为在 Ollama 等运行时中加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供多平台提示词文件（Ollama/LM Studio/Cursor/Claude Code/Codex）
- Modelfile 一条命令构建 Ollama 模型
- 生成 Proteus ISIS-ARES 兼容网表与布局策略
- 内置降额规则与非理想元件（ESR/ESL/TCR/寄生参数）约束

## 适用场景

- 让本地 LLM 辅助 PCB 布局与布线决策
- 按工程规范生成嵌入式 C 代码并做调试分析
- 在 Proteus 流程中生成兼容网表与元件布局策略

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A system prompt that turns local and cloud LLMs into a senior electrical and electronics engineer.
> L5: Built for hardware design, embedded firmware, power electronics, PCB layout, and debugging workflows. Works with Oll
> L21: - `system_prompt.md` - Main skill definition for Ollama, LM Studio, and general use

## 星数曲线

```mermaid
xychart-beta
    title "Schraider/ee-skill 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `092fc976c4ef` · [字段定义](../../DATASET.md)*
