# nagisanzenin/nonhuman

⭐ 268 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/nagisanzenin/nonhuman) · 个人维护

**面向编程 agent 的 700-token 技能：降低计费 token 消耗**

nonhuman 是一个约 700 token 的 agent skill，通过 5 条运行规则（批量工具调用、精简输出、保留类型签名与安全防护等）改变编程 agent 的执行方式，目标是降低每次正确结果的计费 token 成本。提供成本核算公式与 SWE-Bench Pro 上 4 个模型的基准数据及验证脚本。通过 Claude Code 插件市场、Antigravity 等安装，其他 agent 复制 rules/ 目录文件或追加 AGENTS.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 700-token 单文件技能，适配多种编程 agent（Claude Code、Codex、Gemini CLI、Cursor 等）
- 5 条运行规则：减少调用次数、裁剪临时输出、保留安全防护代码
- 给出 agent 运行成本数学模型与计费账目核对脚本 scripts/verify.py
- 在 16 个 SWE-Bench Pro held-out 任务上公布 4 个模型的成本与解决率数据

## 适用场景

- 为团队常用的编程 agent 降低计费 token 开销
- 在保持安全测试通过率的前提下精简 agent 生成行为
- 按 AGENTS.md 规范为多种 agent 统一配置编码规则

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Agent-first coding mode. One 700-token skill for any coding agent.**
> L26:  All supported agents &amp; IDEs (Codex, Gemini CLI, Cursor, Windsurf, Cline, Copilot, Kiro, AGENTS.md)
> L39: Agent-written code is increasingly read only by agents. Comments, padding, narration, and extra round-trips serve a

## 星数曲线

```mermaid
xychart-beta
    title "nagisanzenin/nonhuman 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 100 --> 234
    line [111, 138, 142, 145, 146, 149, 150, 151, 154, 168, 223]
```

2026-12-02 111 → 2026-12-17 223（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `34c7d7e569dc` · [字段定义](../../DATASET.md)*
