# fossuav/aap

⭐ 21 · Python · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/fossuav/aap) · 个人维护

**为 ArduPilot 开发者提供用 LLM 生成/修改自动驾驶代码的规则文档**

面向 ArduPilot 自动驾驶仪平台的一组指南文档（playbooks），用规则与约束指导 LLM 生成符合架构、风格、日志与回放标准的代码。支持六种使用模式：Claude Code、Codex、Gemini CLI、Google Antigravity、Grok Build 以及任意对话式 LLM。安装脚本向 ArduPilot 仓库写入分模块的 CLAUDE.md 指南、斜杠命令技能（日志分析、autotest、固件构建、SITL 仿真等）及 PreToolUse/PostToolUse/git 钩子，用于自动执行提交规范并要求推送授权令牌。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种 LLM 使用模式（Claude Code、Codex、Gemini CLI、Antigravity、Grok Build、对话式）
- 按模块划分的 CLAUDE.md：Lua 脚本、EKF3、ChibiOS 板级移植、autotest 等
- /log-analyze 等 14 个分析脚本：FFT、光流、推力标定、回放对比
- 钩子强制执行 git 提交规范，推送需短时效授权令牌

## 适用场景

- 让 Claude Code 按.ArduPilot 开发规范生成或修改固件代码
- 用斜杠命令分析 DataFlash 飞行日志并定位振荡/滤波问题
- 在受控授权下让 agent 运行构建、测试与 SITL 仿真

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: This project provides guidance documents for using Large Language Models (LLMs) to generate and modify code for the 
> L16: The playbooks contain rules and constraints that ensure generated code is safe, testable, and consistent with ArduP

## 星数曲线

```mermaid
xychart-beta
    title "fossuav/aap 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-15", "2026-12-26"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-27 20 → 2026-12-26 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `020bab0fa86c` · [字段定义](../../DATASET.md)*
