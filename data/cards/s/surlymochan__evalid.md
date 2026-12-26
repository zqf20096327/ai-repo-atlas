# surlymochan/evalid

⭐ 11 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/surlymochan/evalid) · [官网](https://www.npmjs.com/package/@surlymochan/openflow) · 个人维护

**为编码 agent 的测试声明做密封重放的运行时验证层**

evalid 是面向编码 agent 的运行时验证工具：测试运行时对文件树哈希密封（含命令、退出码、输出），验证时复制密封快照到干净目录重放，比对退出码与失败类别，检测 agent 在运行后篡改测试；规范澄清、代码评审与测试验证均为确定性代码，不用 LLM judge、零 token 检查开销。每次交付附带声明-证据台账及各阶段时间与 token 成本。提供 evalid CLI（可从 Codex、Claude Code、Cursor 等驱动）、npm 全局安装与 GitHub Action（每个 PR 验证密封证明并回帖）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 密封快照干净重放：哈希绑定命令、退出码与输出，运行后改测试即破坏密封
- 零 LLM judge 管线：检查阶段全部为确定性代码，零 token 开销
- 声明-证据台账附各阶段时间与 token 成本，账本与墙钟偏差>5% 自标不可信
- 同一 CLI 驱动 Codex/Claude Code/Cursor/OpenCode/Gemini，另有 GitHub Action 验证 PR 证明

## 适用场景

- 在 PR 上自动核验 agent 声称的 TDD 红/绿证明是否真实执行
- 拦截 agent 伪造测试证据或跳过失败测试的交付
- 用 YAML 工作流管理 spec→实现→验证循环并跨会话保留上下文

## 场景标签

`工作流自动化` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L11: evalid is a runtime verification layer for coding agents. Your agent says the tests pass — evalid seals the run, re
> L21: Underneath, a workflow engine (spec → implement → verify loops with per-phase budgets) produces the work that gets 
> L130: Requires Node.js ≥ 22.5 (for `node:sqlite`) and Python 3 (atoms are small Python scripts).

## 星数曲线

```mermaid
xychart-beta
    title "surlymochan/evalid 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-22", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-18 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c4a2cdfd8534` · [字段定义](../../DATASET.md)*
