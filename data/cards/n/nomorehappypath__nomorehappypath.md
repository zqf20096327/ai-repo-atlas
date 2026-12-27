# nomorehappypath/nomorehappypath

⭐ 48 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/nomorehappypath/nomorehappypath) · [官网](https://nomorehappypath.com) · 个人维护

**给开发者的 AI 软件交付编排系统：用已有订阅跑多角色 Agent**

开源的 AI 软件交付系统，把开发流程组织成产品、QA、工程、安全、评审、CTO、发布等部门，共 26 个步骤、6 个阶段，通过 Mission Control 网页界面展示每个任务状态。核心机制包括：测试先行并由平台锁定（Agent 不可编辑）、评审角色强制来自与构建者不同的厂商、任务看板仅能通过受管命令修改、每个 Agent 运行在操作系统级沙箱中。运行在用户已有的 Codex CLI、Claude Code CLI、Gemini (Antigravity) CLI 账户与订阅上。限制：Agent 可更改用户主目录内任意文件，沙箱不保护其他文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三角色（构建者/独立评审/CTO）可由 Codex、Claude 或 Gemini 分别担任，评审者强制跨厂商
- 测试先行且由平台锁定，测试必须先证明可失败才计入
- Agent 通过受管命令操作任务看板，不能直接编辑平台记录
- macOS/Linux 操作系统级 Agent 沙箱，26 步交付流程与 Mission Control 面板

## 适用场景

- 用已有的 Claude/Codex 订阅以流程化方式从需求到验收交付软件项目
- 要求测试先写、锁定且评审方与构建方不同厂商的 AI 编码流程
- 在 Mission Control 中按纯文本追踪每个任务的成本、步骤与评审证据

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L7: NoMoreHappyPath (nomorehappypath.com) is an open-source delivery system for building commercial software with AI age
> L61: 4. **In Settings:** choose a provider for each of the three roles (Delivery, Reviewer, CTO) from the CLIs you insta

## 星数曲线

```mermaid
xychart-beta
    title "nomorehappypath/nomorehappypath 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-24", "2026-12-27"]
    y-axis "stars" 40 --> 49
    line [41, 42, 43, 44, 45, 46, 47, 48, 48]
```

2026-11-28 41 → 2026-12-27 48（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `aa5902c74f4b` · [字段定义](../../DATASET.md)*
