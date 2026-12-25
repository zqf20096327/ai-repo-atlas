# nomorehappypath/nomorehappypath

⭐ 48 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/nomorehappypath/nomorehappypath) · [官网](https://nomorehappypath.com) · 个人维护

**为个人开发者提供带治理机制的 AI 编码代理交付系统**

开源的软件交付编排系统，将开发流程组织为产品、QA、工程、安全、发布等角色，由 Codex CLI、Claude Code CLI 和可选的 Gemini（Antigravity）CLI 承担。关键机制：26 步六阶段流程、跨厂商独立评审、测试先行并锁定、代理不可直接编辑的任务看板、操作系统级沙箱。用户以 CEO 角色审批每步产出。要求 macOS 13+/Linux、Python 3.9+，任选两个支持的 CLI 并登录；Linux 另需 tmux 与 bubblewrap。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 步六阶段交付流程，含测试先行锁定与跨厂商独立评审
- Mission Control 网页面板逐步展示任务进度与成本
- 三个角色（Builder/Reviewer/CTO）可在 Codex、Claude、Gemini 间分配，评审者与构建者必须来自不同厂商
- 操作系统强制沙箱隔离平台记录与安装

## 适用场景

- 用已有的 Claude/Codex 订阅按流程交付商业软件
- 要求测试先写且不可被构建代理修改的团队
- 需要跨厂商交叉评审降低单点代理风险的场景

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: NoMoreHappyPath (nomorehappypath.com) is an open-source delivery system for building commercial software with AI age
> L82: - **A team of agents.** A builder, an independent reviewer from a different AI company, and a CTO that watches the 

## 星数曲线

```mermaid
xychart-beta
    title "nomorehappypath/nomorehappypath 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 39 --> 49
    line [40, 41, 42, 43, 44, 45, 46, 47, 48, 48]
```

2026-11-26 40 → 2026-12-25 48（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `a8dc4aad4dac` · [字段定义](../../DATASET.md)*
