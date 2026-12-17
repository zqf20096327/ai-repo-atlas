# gogoymh/decision-model-guided-function-calling

⭐ 8 · Java · MIT · 推送 2026-12-09 · [GitHub](https://github.com/gogoymh/decision-model-guided-function-calling) · [官网](https://goyodrive.com/) · 个人维护

**给 agent 开发者的 function call 验证 SDK：用决策模型过滤错误调用**

DM-Call 是一个 function calling 验证 SDK，提供 Python/TypeScript/Go/Rust/Java 五种语言实现并共享同一 conformance 测试套件。机制：将 LLM 生成器与决策模型分离，对每个候选调用返回函数选择与参数两个概率分数，通过本地 schema 检查加 0.5 阈值判定是否接受；被拒绝的调用连同 Hybrid 反馈（分数加五个等宽标签）进入累积历史供生成器重试，验证过程不执行任何代码。已有 agent 可不改代码直接用 verify() 检查来自 OpenAI/Anthropic/Google SDK 的调用。包尚未发布到 PyPI/npm/crates.io/Maven Central，仅能从本仓库安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成器与决策模型分离：函数选择与参数各返回概率分数，0.5 阈值判定接受
- Hybrid 反馈：分数加五档标签，被拒调用进入累积历史驱动修复循环
- verify() 可直接检查来自 OpenAI、Anthropic 或 Google SDK 的调用，无需改动现有 agent
- 五语言实现共享同一 spec/ conformance 套件与相同默认行为

## 适用场景

- 在执行前拦截选错函数或填错参数的 tool call
- 给不修改的存量 agent 加一层调用验证
- 按论文方法复现 BFCL / API-Bank 上的调用修复实验

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L56: A function call can be valid JSON and still be wrong. The model picks the wrong function, fills in a value nobody g
> L50: > Already have an agent? Keep it. `dmcall.verify(messages, tool_calls, tools)` checks calls from the OpenAI, Anthro
> L140: |Python|`src/dmcall`|`pip install "git+https://github.com/gogoymh/decision-model-guided-function-calling.git"`|Pyt

## 星数曲线

```mermaid
xychart-beta
    title "gogoymh/decision-model-guided-function-calling 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-17"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-10 7 → 2026-12-17 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `f7017fc73bf0` · [字段定义](../../DATASET.md)*
