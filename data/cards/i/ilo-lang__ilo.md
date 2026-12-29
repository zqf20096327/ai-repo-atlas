# ilo-lang/ilo

⭐ 16 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ilo-lang/ilo) · [官网](https://ilo-lang.ai) · 个人维护

**为 AI agent 设计的极简 token 编程语言及编译器/解释器**

一门以 token 消耗为设计目标的实验性编程语言，采用前缀表示法、位置参数与紧凑错误码，执行前做类型校验。提供 Rust 编写的 AOT/Cranelift/VM 多种执行路径、标准库（数学/统计/线性代数/文本/HTTP）、包注册表与 JS 编译目标。发行渠道包括安装脚本、npm、cargo，并作为 Agent Skill 安装到 Claude Code 等 agent；语言定位面向使用 LLM 与 AI agent 编写程序的开发者。README 注明为 1.0 前实验版本，可能出现破坏性变更。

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

- 前缀表示法与位置参数，README 给出的样例在 4 行函数上 token 为 Python 的 0.74×、字符为 0.35×
- 执行前类型校验，错误以单 token 错误码（如 ILO-T004）形式反馈
- 标准库覆盖数学、统计、线性代数、文本、时间、JSONL、并发 HTTP 与并行 fan-out
- 以 Agent Skill 形式安装到 Claude Code/Claude Cowork，`ilo -ai` 输出面向 LLM 系统提示的紧凑规范

## 适用场景

- 让 AI agent 生成和执行 token 开销更低的程序
- 在 agent 工作流中以结构化错误码替代堆栈追踪来修正代码
- 用 ilo 编写数据处理管道（过滤、求和、并行映射、HTTP 请求）

## 场景标签

 · 领域:编程语言/开发者工具

## 证据(README 行号)

> L3: *A programming language AI agents write, not humans. Named from Toki Pona for "tool".*
> L20: AI agents pay three costs per program: generation tokens, error feedback, retries. ilo cuts all three:
> L221: ilo ships as an Agent Skill. Install the plugin and the agent learns ilo automatically.

## 星数曲线

```mermaid
xychart-beta
    title "ilo-lang/ilo 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-29"]
    y-axis "stars" 11 --> 17
    line [13, 12, 14, 15, 16, 16]
```

2026-11-30 13 → 2026-12-29 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `af103fea9962` · [字段定义](../../DATASET.md)*
