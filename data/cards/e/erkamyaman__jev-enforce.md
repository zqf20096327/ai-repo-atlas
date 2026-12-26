# erkamyaman/jev-enforce

⭐ 30 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/erkamyaman/jev-enforce) · [官网](https://www.npmjs.com/package/jev-enforce) · 个人维护

**Claude Code 插件：用 Jev 逐轮校验回复和编辑是否遵守规则文件**

以 Claude Code 插件与 npm CLI 形式发布的规则校验工具：读取 CLAUDE.md/AGENTS.md 等规则文件并把每条规则排序缓存，通过 Stop 与 PostToolUse 钩子在每轮结束时把回复文本与被编辑文件发送到 TypeSafe 的 Jev，逐条规则返回类型化是/否判定，违规规则以 block 决定引用回给 Claude 使其当场修正。需要 Node 18+ 与 TYPESAFE_API_KEY；作者自述约 1/15 误报且无法检查文本外的状态。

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

- 读取 Claude Code 同套规则文件并按其优先级匹配
- Stop/PostToolUse 钩子在每轮检查回复与 Edit/Write/MultiEdit 编辑
- 违规规则以 decision:block 引用返回，Claude 同轮修正
- 提供 CLI，可在 CI 中对变更文件做规则检查

## 适用场景

- 防止 Claude 在长会话中偏离 CLAUDE.md 约定
- 在 CI 中对改动文件批量校验规则遵守情况
- 用 end 模式让一轮多次编辑只付一次检查开销

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: Claude Code plugin that checks every reply and every file edit against your CLAUDE.md (or AGENTS.md), using TypeSafe
> L50: - A `Stop` hook checks the final reply. A `PostToolUse` hook checks Edit, Write and MultiEdit.

## 星数曲线

```mermaid
xychart-beta
    title "erkamyaman/jev-enforce 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 17 --> 31
    line [18, 19, 20, 22, 26, 28, 27, 28, 29, 30]
```

2026-11-27 18 → 2026-12-26 30（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d80cba4108ad` · [字段定义](../../DATASET.md)*
