# Micrurus-Ai/Corvid-lang

⭐ 258 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Micrurus-Ai/Corvid-lang) · 组织维护

**为 AI 应用开发者提供的编译期校验 AI 调用的编程语言**

Corvid 是一门通用编程语言，目前处于 pre-1.0 阶段。它将界面、后端与 AI 层放进同一程序：类型或表只声明一次，编译器据此生成数据库行、HTTP 端点、TypeScript 客户端及 Swift/Kotlin/Python SDK。针对 AI 的机制包括：prompt 返回声明类型并支持自动修复重试、静态成本预算（超出则不编译）、不可逆工具需 approve 步骤、检索值带 Grounded<T> 来源标注、调用记录可离线回放。提供 macOS/Linux 安装脚本、VS Code 系编辑器扩展及 corvid tour 可运行示例目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- prompt 返回声明类型，回复不匹配时发送错误并重试
- 编译期静态预算检查，最坏情况成本超限则不编译
- 不可逆工具调用需 approve 步骤，不可信文本无法触达
- 模型与工具调用全程记录，corvid replay 离线复现同一结果

## 适用场景

- 构建包含 agent 步骤且需审批与预算控制的 Web 应用
- 调试无法复现的 AI 输出时回放已录制的调用轨迹
- 为同一动作同时服务人类界面与 AI 助手，避免重复 API

## 场景标签

 · 领域:编程语言/AI 应用开发

## 证据(README 行号)

> L5: Corvid is a general-purpose programming language. A small app takes a few lines, and a team can build a large AI app
> L24: |**Model output is untyped text.** A parser breaks the day the model phrases things differently.|A prompt returns a
> L106: - **Agents** with typed tools, approvals, budgets, step limits, evaluations and replay. Prompts

## 星数曲线

```mermaid
xychart-beta
    title "Micrurus-Ai/Corvid-lang 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-27", "2026-11-29", "2026-12-05"]
    y-axis "stars" 256 --> 259
    line [258, 257, 258, 258]
```

2026-11-02 258 → 2026-12-05 258（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `346110c67f32` · [字段定义](../../DATASET.md)*
