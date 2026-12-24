# dshakes/compass

⭐ 24 · Shell · MIT · 推送 2026-12-21 · [GitHub](https://github.com/dshakes/compass) · [官网](https://dshakes.github.io/compass/) · 个人维护

**为 Claude Code/Codex/Gemini 编码代理提供护栏、预算上限与自修复 PR 循环的配置层**

本地优先的配置层，为 Claude Code、Codex 与 Gemini 编码代理提供三类约束：预算硬上限（达到上限后在下一次工具调用前中止会话）、危险命令与密钥写入的前置拦截、以及跨模型审计的 PR 自修复循环（Claude 审查、Codex 与 Gemini 交叉审计，自动推送修复直到检查通过，最终由人工合并）。护栏策略在 CI 中对照标注语料评测（bench/redteam/flow 命令），支持 profile 预设与只允许收紧的仓库级策略。通过 git clone 脚本或 Claude Code 插件市场安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- COMPASS_MAX_USD 预算上限在下次工具调用前硬停会话
- PR 自修复循环：审查+安全检查+双模型交叉审计，轮次封顶，人工保留合并权
- 护栏与红队评测命令（bench/redteam/flow）对照标注语料打分
- 无遥测、无服务，git pull 更新，发布带 SLSA provenance 校验

## 适用场景

- 给编码代理设置花费上限，防止无人值守时跑高账单
- 阻止代理执行 rm -rf 类危险命令或写密钥文件
- 让 PR 自动接受审查与修复直到检查变绿，再由人工合并

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: **compass is a local-first config layer for Claude Code, Codex & Gemini that stops your agent from doing three thin
> L117:  Autonomous SDLC loop: push a PR → Reviewer, Auditor (second model), Security, QA run in parallel → BLOCKING label

## 星数曲线

```mermaid
xychart-beta
    title "dshakes/compass 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-16", "2026-12-24"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-25 23 → 2026-12-24 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `507e004b5fc8` · [字段定义](../../DATASET.md)*
