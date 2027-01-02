# taxideftis/bathos

⭐ 32 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/taxideftis/bathos) · [官网](https://bathos.cc) · 个人维护 · 中文 README

**把单个 Claude Code 会话编排成 17 角色 7 波次开发流水线的方法包**

BATHOS 是运行在 Claude Code 之上的工作流编排方法包：通过 .claude/ 下的斜杠命令、17 个专家角色与 hooks 驱动 7 波次交付管线（分析→发现→设计→Story Gate→实现→验证），由一个 Rust 编译的 bathos 二进制确定性地执行状态、门禁、波次转换与规模自适应路由（Lv0–4）。W3 产出自包含 story 文件，FAIL 时 hook 物理阻断进入实现。需 Claude Code v2.1.32+ 与实验性 Agent Teams 功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个专家角色跨 7 波次管线协作，含独立审查与防篡改审计链
- Rust 静态二进制 bathos 确定性执行门禁与路由（Lv0–4）
- W3 Story Gate FAIL 时由 gate-enforce hook 物理阻断进入 W5
- bash 与 PowerShell 双套 hooks，支持 macOS/Linux/Windows/WSL

## 适用场景

- 用 Claude Code 从零开发一个新服务的端到端流程
- 在 AI 辅助开发中强制执行设计与实现之间的就绪门禁
- 按项目规模（stakes）自适应选择流程层级以控制 token 成本

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L15: BATHOS turns a **single Claude Code session into a disciplined product team** — 17 specialist roles, a 7-wave deliv
> L60: |**Orchestration**|Markdown **slash commands**, **roles**, and **hooks** under `.claude/`|Runs waves; spawns / revi
> L67: - **Claude Code v2.1.32+** with the **Agent Teams** experimental feature enabled

## 星数曲线

```mermaid
xychart-beta
    title "taxideftis/bathos 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-12-31 32 → 2027-01-02 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ed36cea81d30` · [字段定义](../../DATASET.md)*
