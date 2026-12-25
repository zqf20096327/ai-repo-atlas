# mthines/agent-skills

⭐ 25 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mthines/agent-skills) · 个人维护

**为 AI 编码助手提供技能集：从意图到合并的守门工作流**

一组安装到 AI 编码助手（Claude Code、Cursor 等 Agent Skills 兼容工具）的技能集合，覆盖 49 个技能，按 workflow/quality/delivery/testing/design/analysis/authoring 七类组织。核心机制是以 PR 中的密封验收标准（Done 行与证据方式）为唯一契约：Intent 写标准、Build 循环构建、Prove 用浏览器/遥测验证、Review 独立评审、Ship 经脚本门禁合并；另有 /atelier 实验性命令接管从请求到合并的全流程。每个技能经有/无对比评测筛选，评测数据在 README 中给出。安装方式为 git clone 后运行符号链接脚本，或 npx skills add 安装冻结副本。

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

- 49 个技能按 7 类组织，安装到 Claude Code 等 9 种 Agent Skills 兼容工具
- Intent→Build→Prove→Review→Ship 的密封验收标准工作流
- /atelier 命令从请求到 squash-merge 全流程，脚本门禁拒绝未闭环评审线程
- 每个技能经有/无对比评测筛选，给出 recall/误报率等评测数据

## 适用场景

- 让编码助手按密封验收标准完成从开发到合并的流程
- 对 PR 做独立的只读评审或收敛式评审循环
- 用 Playwright 验证 UI 标准、用遥测验证数据链路
- 管理技能本身：创建、诊断和剪枝技能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: The skills install into Claude Code, Amp, Cursor, Codex, Gemini CLI, Copilot, Windsurf, OpenCode, and any other Age
> L86: |Skill|What it does|

## 星数曲线

```mermaid
xychart-beta
    title "mthines/agent-skills 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-05", "2026-12-10", "2026-12-24", "2026-12-25"]
    y-axis "stars" 20 --> 26
    line [21, 22, 23, 24, 25, 25]
```

2026-11-26 21 → 2026-12-25 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0458b6e61b6e` · [字段定义](../../DATASET.md)*
