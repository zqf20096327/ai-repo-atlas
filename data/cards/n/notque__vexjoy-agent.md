# notque/vexjoy-agent

⭐ 452 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/notque/vexjoy-agent) · [官网](https://vexjoy.com) · 个人维护

**为 AI 编码 CLI 提供技能路由、验证门与安全钩子的工具集**

面向 Claude Code、Antigravity CLI、Codex 等编码 CLI 的工具集：通过 /do 命令把自然语言请求路由到 45 个领域技能与 26 条流水线，用 /d 借助 TypeSafe Jev 做意图对齐校验，并以硬钩子阻止直接提交 main、未过 CI 合并 PR 等操作。安装脚本将技能、钩子写入各运行时目录（~/.claude/ 等），需 Python 3.10+、git、bash。分 Tier 1/Tier 2 支持六个 CLI，各平台钩子覆盖度不同。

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

- /do 路由器按任务规模选择主线程或子代理执行模式
- /d 通过 Jev 独立校验请求与待交付意图的对齐
- 硬安全钩子：阻止 main 直推、未审 PR 合并与 CI 未过合并
- 安装脚本支持 --dry-run/--uninstall/--rollback 等回滚选项

## 适用场景

- 让 Claude Code/Codex 等编码 CLI 稳定加载并执行领域技能
- 在团队仓库强制执行 PR 评审与 CI 通过后才可合并的流程
- 用 Jev 校验并记录模型对请求意图的偏离情况

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: 45 skills, 26 pipelines, 48 hooks, 169 scripts. Works across Claude Code (`/do`), Antigravity CLI (`/do`), Codex (`$

## 星数曲线

```mermaid
xychart-beta
    title "notque/vexjoy-agent 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-18", "2026-11-26", "2026-12-06"]
    y-axis "stars" 442 --> 453
    line [443, 448, 449, 450, 451, 452, 452]
```

2026-11-06 443 → 2026-12-06 452（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b1f4c0ec2f68` · [字段定义](../../DATASET.md)*
