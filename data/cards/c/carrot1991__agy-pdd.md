# carrot1991/agy-pdd

⭐ 13 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/carrot1991/agy-pdd) · 个人维护 · 中文 README

**为 Google Antigravity 打造的省 Token 全自动 AI 研发闭环插件**

以 MCP Server + 多 Agent 编排形式运行于 Google Antigravity（Desktop/CLI/IDE）的插件：接收一句需求后自动走分级规划、锁模实施、0-Token 本地门禁、独立双轴 Code Review、P0/P1 阻断修复与自动提交的闭环。通过 S/M/L 难度自动分级路由模型、Prefix Cache 治理与极简子 Agent 降低消耗，并提供 balanced/economy/lean/quality 四档策略。纯 Python 3.10+ 标准库实现，零第三方依赖、零遥测，提供 macOS/Linux/Windows 一键安装脚本与源码安装方式。README 中的 Token 节省与耗时数据来自其自述基准测试。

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

- S/M/L 自动分级路由与四档策略（balanced/economy/lean/quality）
- 0-Token 本地门禁：编译、测试、密钥泄露检测、Static AST 静检
- 独立上下文 Standards + Spec 双轴代码评审与 P0/P1 阻断修复
- Git 基线隔离、敏感文件拦截与零遥测本地运行

## 适用场景

- 让 Antigravity Agent 自动完成从需求到提交的研发闭环
- 在额度受限时按任务难度自动降档模型调用
- 重要改动提交前获得独立上下文的双轴代码评审
- 多语言仓库（Python/Java/Go/TypeScript）的自动化迭代与 Bugfix

## 场景标签

`多智能体` `编码 Agent` `代码审查` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L23: > **一句话定位**：专为 **Google Antigravity（Desktop App / CLI / IDE）** 打造的零外部依赖研发自动化插件（MCP Server + Multi-Agent Orchestrato
> L83: - **环境要求**：Google Antigravity Desktop App / CLI、Python `3.10+`（**零第三方依赖**）、Git
> L145: 不同于简单的 Prompt 模板，AGY PDD 通过确定性 Python 状态机 + MCP 协议把“省额度”和“保质量”做成了硬约束：

## 星数曲线

```mermaid
xychart-beta
    title "carrot1991/agy-pdd 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-30 12 → 2027-01-02 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f9a8082043b8` · [字段定义](../../DATASET.md)*
