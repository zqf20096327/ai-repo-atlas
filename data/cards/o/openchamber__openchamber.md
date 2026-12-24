# openchamber/openchamber

⭐ 13,994 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/openchamber/openchamber) · [官网](https://openchamber.dev/) · 组织维护

**给开发者管理和协调多个 AI 编码代理的工作区**

开源的 AI 编码代理工作区，覆盖桌面（macOS/Windows/Linux）、Web/PWA、VS Code 扩展和移动端。核心机制包括：以 lead 代理指挥其他代理的层级协作、会话目标驱动代理持续工作至完成、Multi-run 将同一任务发给最多五个模型并可用 Fusion 合并结果、代码变更的 AI 引导走读、应用预览中指向元素即可向代理发送截图与报错、GitHub issue/PR 上下文接入、跨设备续接会话、QR 配对与端到端加密的远程访问、定时任务调度与用量成本追踪。代理运行基于 OpenCode，桌面与 CLI 均内置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Multi-run 将同一任务发给最多 5 个模型，Fusion 可合并各结果
- Session Goals 在每轮后检查结果并让代理持续工作直到完成目标
- 支持 lead 代理指挥其他代理并检查其产出
- QR 配对的 Private Relay 远程访问，端到端加密且可随时撤销

## 适用场景

- 在同一工作区协调多个编码代理完成不同子任务
- 将同一任务交给多个模型对比产出后择优合并
- 通过手机或平板随时查看和续接代理会话
- 用定时任务按 cron 周期运行提示词并跟踪成本用量

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L12: ## The home for coding agents
> L176: OpenChamber uses OpenCode to run coding agents. We chose it because it is open source, has a solid API, and is eas
> L14: **Work with one agent or coordinate dozens. Choose your models, run on your own machines and pick up where you left

## 星数曲线

```mermaid
xychart-beta
    title "openchamber/openchamber 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 13127 --> 14072
    line [13205, 13273, 13308, 13336, 13365, 13394, 13425, 13466, 13495, 13515, 13531, 13556, 13589, 13644, 13676, 13688, 13707, 13720, 13747, 13767, 13818, 13849, 13868, 13898, 13938, 13970, 13994]
```

2026-11-25 13,205 → 2026-12-24 13,994（+789）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0867c6f08cda` · [字段定义](../../DATASET.md)*
