# openwizdev/OpenWiz

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/openwizdev/OpenWiz) · [官网](https://openwiz.dev) · 组织维护

**在自有机器上编排编程 Agent 集群的开源内核**

OpenWiz 定位为 agent factory 的开源内核：用户批准一个计划后，由 Claude Code、Codex 等编程 Agent 领取工单，完成构建、评审并合并 PR。机制上以 GitHub issues 作为记录层（规格、工单、状态），用四命令驱动器（version/start/wake/stop）接入本机、VPS、boat.dev、CloudRoom 等宿主，附带驱动器测试套件。安装由编程 Agent 依据发布说明代为执行，要求 Python 3.9+、git 与 GitHub CLI。不托管任何服务器，模型与宿主费用自理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 GitHub issues 存放规格、工单与 Agent 状态，任何遵循规则者可读写
- 驱动器仅答复 version/start/wake/stop 四命令，可用模板接入自选宿主
- 预编译发布安装，无需 Rust 或 Node；Agent 使用各自已登录工具，不触碰登录
- 含 Chrome 侧边栏，本地 Agent 在用户允许的标签页内读取、点击、输入

## 适用场景

- 把批准的计划拆成工单，交给多个编程 Agent 自动实现并合并 PR
- 在本机、VPS 或云端宿主上管理 Agent 集群的启停与心跳唤醒
- 为自有主机编写驱动器并经测试套件验证后接入工厂

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **OpenWiz is the open kernel for agent factories: you approve a plan, and coding agents build, review and merge its 
> L43:  How the repos fit: WizSkills and WizLoops feed OpenWiz, the kernel. OpenWiz drives your agents and machines and wr
> L48: - **Drivers.** A driver is a tiny program, in any language, that answers four commands: `version`, `start`, `wake`,

## 星数曲线

```mermaid
xychart-beta
    title "openwizdev/OpenWiz 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3 --> 28
    line [5, 6, 11, 13, 14, 15, 17, 18, 20, 21, 22, 24, 25, 26, 26]
```

2026-11-24 5 → 2026-12-23 26（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5846ace194ea` · [字段定义](../../DATASET.md)*
