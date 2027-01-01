# eltonliz/pm-os

⭐ 7 · HTML · MIT · 推送 2026-12-27 · [GitHub](https://github.com/eltonliz/pm-os) · [官网](https://eltonliz.github.io/pm-os/) · 个人维护 · 中文 README

**给产品经理的 Spec-IR 驱动 AI 工作流插件**

以 Spec-IR 为核心的 AI 产品经理工作流插件，覆盖 13 个命令入口、6 个只读评审 Subagent、16 个 Skills、28 份行业知识库与 3 个 Hooks。工作流含脑暴、PRD、红队评审、原型、QA、变更管理、发布复盘等阶段，编译前跑 spec_lint 并写入 SHA256 指纹，变更时用 change_scope_guard 限制改动范围。适配 Claude Code 五层原生，也提供 Antigravity 原生插件与 Codex/Cursor 等端的 Skills 跨端安装脚本，支持自动更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Spec-IR 同源编译：PRD/OpenAPI/TS 写入源 Spec SHA256 指纹并支持 --strict 阻断缺项
- 6 角色独立评审团（Breaker/Bypasser/Arch/UX/按需 AI 评审与合规评审）
- 28 份行业知识库与 45 条行业红线断言，普通软件与 AI 产品双轨 PRD 模板
- 提供 Claude Code Marketplace、Antigravity、npx 与 shell/PowerShell 四种安装途径

## 适用场景

- 一句话跑通从脑暴到 PRD 到原型的端到端产品流程
- 存量项目改版时自动生成基线并计算变更影响半径
- 导出交互式 HTML PRD 与研发交接包
- 沉淀项目避坑红线并升级为全局正则自动拦截

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L4: > 一套 **Spec-First 工程级五层工作流插件（13 个 Commands + 6 个独立只读评审 Subagent[4常驻+2按需] + 16 个工程级 Skills & 28 份行业知识库[15深度模型+13速查/C端
> L5: > 适配 **Claude Code（完整 5 层原生）· Google Antigravity（原生插件）· OpenAI Codex / Cursor / Windsurf / Trae / CodeBuddy / WorkBu

## 星数曲线

```mermaid
xychart-beta
    title "eltonliz/pm-os 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 6, 7, 7]
```

2026-12-23 3 → 2027-01-01 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `77138bca0594` · [字段定义](../../DATASET.md)*
