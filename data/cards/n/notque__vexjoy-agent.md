# notque/vexjoy-agent

⭐ 452 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/notque/vexjoy-agent) · [官网](https://vexjoy.com) · 个人维护

**面向 AI 编码 CLI 的技能路由与安全门控工具包**

为 Claude Code、Codex 等 AI 编码 CLI 安装技能与钩子的工具包：/do 路由器读取技能清单、按意图分类加载领域技能与验证门，/d 借助 TypeSafe Jev 做意图对齐复核，/prompt 将模糊请求编译为 5 行任务契约。包含 44 个技能、26 条流水线、48 个钩子与 169 个脚本，并内置硬性安全钩子（阻止 main/master 直接提交、CI 未通过禁止合并等）。需 Python 3.10+、git、bash，通过 install.sh 安装到各运行时目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /do 路由器按意图加载技能、流水线与验证门，跨 6 个 CLI 运行
- /d 用 TypeSafe Jev 做独立意图对齐复核并产出凭证
- 硬性安全钩子：阻止 main/master 直接提交、CI 未通过禁止合并
- 支持 --dry-run/--uninstall/--rollback 等安装器标志

## 适用场景

- 让 AI 编码 CLI 按领域技能执行调试、测试与 PR 流程
- 在提交与合并环节强制执行安全与验证规则
- 对模糊需求先生成任务契约再分派执行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: 44 skills, 26 pipelines, 48 hooks, 169 scripts. Works across Claude Code (`/do`), Antigravity CLI (`/do`), Codex (`$
> L75: `/do` runs before work begins:
> L178: |Tier|CLI|Entry point|Support level|

## 星数曲线

```mermaid
xychart-beta
    title "notque/vexjoy-agent 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-18", "2026-11-26", "2026-12-05"]
    y-axis "stars" 442 --> 453
    line [444, 443, 448, 449, 450, 451, 452, 452]
```

2026-11-02 444 → 2026-12-05 452（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `83f1132b593f` · [字段定义](../../DATASET.md)*
