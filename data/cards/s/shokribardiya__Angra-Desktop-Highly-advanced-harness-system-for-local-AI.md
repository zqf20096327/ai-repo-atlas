# shokribardiya/Angra-Desktop-Highly-advanced-harness-system-for-local-AI

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/shokribardiya/Angra-Desktop-Highly-advanced-harness-system-for-local-AI) · [官网](https://shokribardiya.github.io/Angra_AI/) · 个人维护

**本地 AI 桌面工作台：受监督的工具运行时编排 agent 任务**

ANGRA Desktop 将本地语言模型（默认经 LM Studio 本地服务器）接入一个受监督的工具运行时：harness 层介导工具访问、权限级别、资源预算、审批与任务状态。内置多种专业 agent 角色（研究、调试、安全分析、CAD/工作室等），支持 Agent/Chat 双模式、沙箱与工作区分离的 diff 审批工作流、安全扫描报告导出、DUO 双模型协作与可选语音输入。仅面向 Windows 10/11，通过 PowerShell 启动器安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- harness 层介导权限、审批、预算与任务状态，模型不直接操作机器
- 沙箱与真实工作区分离，工作区修改以 diff 提案形式需审批
- 内置 General/Researcher/Debugger/Security Analyst 等多专业 agent 角色
- 支持 DUO 双模型协作与本地语音（faster-whisper/whisper.cpp）

## 适用场景

- 在本地运行的多步 agent 中执行代码调试与研究任务
- 对自己拥有的项目做授权安全审计并导出 SARIF/补丁报告
- 通过审批制 diff 工作流让 agent 提出可审查的代码修改
- 在 CAD/分子/数学等技术工作区中配合模型开展任务

## 场景标签

`网络安全` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L4: ANGRA is a desktop AI workbench by **Oblivion**. It connects language
> L8: The key idea is simple: **the model does not directly own the machine or
> L10: permissions, resource budgets, approvals, task state, and verification.

## 星数曲线

```mermaid
xychart-beta
    title "shokribardiya/Angra-Desktop-Highly-advanced-harness-system-for-local-AI 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-10 6 → 2026-12-12 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `669f9d530dc7` · [字段定义](../../DATASET.md)*
