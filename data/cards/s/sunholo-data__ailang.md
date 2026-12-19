# sunholo-data/ailang

⭐ 39 · Go · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/sunholo-data/ailang) · [官网](http://ailang.sunholo.com/) · 组织维护

**供 AI 编码智能体使用的确定性函数式编程语言**

AILANG 是纯函数式、效果类型语言，作为 AI 生成代码的确定性执行基底，提供 CLI、REPL、LSP 与能力式效果系统，配合 Z3 检查的 requires/ensures 契约与内联测试。设计面向 AI 编码智能体：通过 Bootstrap 包向 Claude Code 与 OpenAI Codex 打包技能、MCP 工具（ailang_check/run/eval 等）与语法教学提示。另附基于 Gemma 微调的 12B 开放权重本地模型。CLI 经 shell 脚本或发布包安装，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯函数式、效果类型语言，可重放执行与结构化追踪
- 向 Claude Code 与 OpenAI Codex 打包插件、技能与本地 MCP 工具
- 基于 Gemma 微调的 12B 开放权重本地模型（Apache 2.0）
- 二进制内置 LSP，支持 VS Code 一键安装

## 适用场景

- 让 AI 编码智能体在确定性语义下生成并验证代码
- 本地运行针对 AILANG 微调的开源模型
- 多智能体协作开发中做可校验的执行基底

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: AILANG is a purely functional, effect-typed language designed as a **deterministic execution substrate** for AI-gen
> L25: AILANG is designed to be used by AI coding agents. The

## 星数曲线

```mermaid
xychart-beta
    title "sunholo-data/ailang 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-02", "2026-12-19"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-11-20 38 → 2026-12-19 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e626c7793bdb` · [字段定义](../../DATASET.md)*
