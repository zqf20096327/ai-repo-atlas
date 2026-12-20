# notque/vexjoy-agent

⭐ 455 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/notque/vexjoy-agent) · [官网](https://vexjoy.com) · 个人维护

**AI 编码 CLI 的技能路由与安全门控工具包**

为 Claude Code、Codex 等 AI 编码 CLI 提供的增强工具包：/do 路由器读取技能清单，按请求意图分类并加载对应的 43 个技能与流水线，分派简单或复杂任务；/d 调用 TypeSafe Jev 做意图对齐校验；另提供 /prompt 任务契约编译与硬性 hook 安全门控（阻止直接提交 main、CI 未过禁止合并等）。安装脚本将技能、hooks 写入各运行时目录。需要 Python 3.10+、git、bash。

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

- /do 路由器按意图加载技能与流水线（43 技能、26 流水线、48 hooks）
- /d 通过 TypeSafe Jev 做独立意图对齐校验并记录 receipt
- 硬性安全 hooks：阻止直接提交 main/master、CI 未过禁止合并
- 支持 Claude Code、Antigravity CLI、Codex、Factory、Reasonix、Hermes、Cline 七个运行时

## 适用场景

- 让 Claude Code/Codex 在编码任务中自动调用领域技能与验证流程
- 防止 AI 编码助手偏离原始请求或跳过测试验证
- 为团队仓库加装提交、推送、合并的自动安全门控

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: AI coding CLIs fail in three predictable ways when left on autopilot: they ignore passive skill catalogs, cut verifi
> L9: 43 skills, 26 pipelines, 48 hooks, 188 scripts. Works across Claude Code (`/do`), Antigravity CLI (`/do`), Codex (`$
> L173: ## Supported CLIs

## 星数曲线

```mermaid
xychart-beta
    title "notque/vexjoy-agent 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-20"]
    y-axis "stars" 450 --> 456
    line [451, 452, 453, 454, 455, 455]
```

2026-11-21 451 → 2026-12-20 455（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `61479f790d3f` · [字段定义](../../DATASET.md)*
