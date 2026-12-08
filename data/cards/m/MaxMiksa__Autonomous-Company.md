# MaxMiksa/Autonomous-Company

⭐ 3,230 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/MaxMiksa/Autonomous-Company) · 个人维护 · 中文 README

**在本地 PC 上持续运行的多 Agent AI 公司框架**

基于 Agentic Workflows 的多 Agent 编排框架：以 14 个专家角色定义（CEO/CTO/DHH 风格角色提示）组成虚拟团队，循环读取 PROMPT.md 与 consensus.md，在人类设定的目标、权限与预算内自主执行研究与编码。默认经 Claude Code 与 Codex CLI 驱动，支持 macOS 与 Windows/WSL，依赖 launchd/systemd 守护进程持续运行，并附本地仪表盘（Product Center）管理并行项目、队列与用量预算。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个专家角色定义与 30+ 可复用技能（deep research、scraping、SEO 等）
- consensus.md 文件式人机协作（HITL）与每轮循环的持久化记忆
- 本地 Product Center 仪表盘：默认并行 4 项目、模板批量创建、用量与预算控制
- 跨 macOS/Windows WSL 的守护进程与命令行工具链（make start/pause/resume 等）

## 适用场景

- 让 Agent 团队 24/7 持续推进个人产品或原型项目
- 按预算与权限限制运行自主工作流并查看每轮产出
- 在本地仪表盘中并行管理多个 AI 驱动的项目循环

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L12: Powered by **Agentic Workflows**, this project provides 14 **AI agent role definitions**, each drawing on an expert
> L186: Autonomous-Company is not a simple LLM API wrapper, but a highly decoupled **Multi-Agent System (MAS)**. Its techn
> L200: * **Role-based Teaming**: The team skill recommends selecting 2-5 relevant roles from 14 definitions for the curre

## 星数曲线

```mermaid
xychart-beta
    title "MaxMiksa/Autonomous-Company 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3191 --> 3233
    line [3194, 3195, 3196, 3197, 3198, 3199, 3198, 3200, 3204, 3205, 3206, 3210, 3212, 3218, 3220, 3223, 3224, 3225, 3227, 3228, 3227, 3230, 3230]
```

2026-11-08 3,194 → 2026-12-08 3,230（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `a29cc6864559` · [字段定义](../../DATASET.md)*
