# NekomyaDev/nudge

⭐ 20 · Rust · Apache-2.0 · 推送 2026-11-05 · [GitHub](https://github.com/NekomyaDev/nudge) · [官网](https://github.com/NekomyaDev/nudge) · 组织维护 · 中文 README

**面向 LLM agent 的类型化可回放编程语言，编译到 Python/TypeScript**

Nudge 是一门为 AI agent 设计的编程语言，自带字节码运行时与独立编译器，可编译到 Python 和 TypeScript。语言层面将 LLM 输出 schema 作为一等类型在编译期校验，函数签名显式声明 14 种副作用（LLM/Tool/IO 等）并由编译器检查，每次运行生成 NTF 确定性 trace 用于 $0 回放与 CI 回归测试，预算作为编译期与运行期强制契约。安装提供一行脚本、Snap、Docker 与预编译二进制，无需 API key 即可用内置 fake provider 本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 输出 schema 为一等类型，违规自动触发修复，编译期校验
- 14 种类型化副作用在函数签名声明并由编译器检查
- 每次运行生成确定性 NTF trace，支持 $0 回放与 CI 回归门
- 预算作为硬契约由编译器与运行时强制执行

## 适用场景

- 为 agent 项目获取编译期类型检查与成本上限
- 用确定性回放做 agent 回归测试
- 把 agent 编译进现有 Python/TypeScript 服务
- 从模板快速生成 triage/chatbot/rag-agent 项目骨架

## 场景标签

`Agent 框架` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A typed, replayable, budget-aware programming language for AI agents.
> L7:  Native bytecode runtime and standalone compiler. Compiles to Python and TypeScript.
> L29: Production agents are still held together with glue code: prompt chains parsed by hand, tool calls wrapped in try/e

## 星数曲线

```mermaid
xychart-beta
    title "NekomyaDev/nudge 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-21 20 → 2026-12-20 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5a8e7647fb98` · [字段定义](../../DATASET.md)*
