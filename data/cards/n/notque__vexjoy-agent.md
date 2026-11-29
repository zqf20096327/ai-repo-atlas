# notque/vexjoy-agent

⭐ 452 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/notque/vexjoy-agent) · [官网](https://vexjoy.com) · 个人维护

**为 AI 编码 CLI 提供技能路由与安全门控的工具包**

面向 Claude Code、Codex、Antigravity 等 AI 编码 CLI 的技能与工作流工具包：`/do` 路由器读取技能清单，将自然语言请求分类并派发到对应技能、worker 与流水线阶段；`/d` 借助 TypeSafe Jev 做意图核对门控；另含 47 个 hooks 阻断直接提交 main、CI 未过即合并等操作。要求 Python 3.10+、git、bash，通过 install.sh 安装到各 CLI 的配置目录，支持 --dry-run、--target、--uninstall 等安装选项。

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

- 43 个技能、26 条流水线、47 个 hooks、159 个脚本
- /do 路由器按任务规模选择直答、主线程或子代理派发
- /d 通过 Jev 收据在派发前核对意图，收据存入 learning.db
- 硬性安全门控阻断 main 提交、未经审查的 push 与 CI 未过的合并

## 适用场景

- 在 Claude Code/Codex 中用自然语言驱动调试、审查与发布流程
- 阻止 AI 编码代理绕过测试或擅自扩大改动范围
- 为多个 AI CLI 统一安装和同步技能与钩子配置

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: AI coding CLIs fail in three predictable ways when left on autopilot: they ignore passive skill catalogs, cut verifi
> L9: 43 skills, 26 pipelines, 47 hooks, 159 scripts. Works across Claude Code (`/do`), Antigravity CLI (`/do`), Codex (`$

## 星数曲线

```mermaid
xychart-beta
    title "notque/vexjoy-agent 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-18", "2026-11-26", "2026-11-29"]
    y-axis "stars" 442 --> 453
    line [443, 444, 443, 448, 449, 450, 451, 452, 452]
```

2026-10-27 443 → 2026-11-29 452（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e02e47a14e6e` · [字段定义](../../DATASET.md)*
