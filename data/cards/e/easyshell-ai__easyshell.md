# easyshell-ai/easyshell

⭐ 122 · Java · MIT · 推送 2026-12-21 · [GitHub](https://github.com/easyshell-ai/easyshell) · [官网](https://easyshell.ai) · 组织维护 · 中文 README

**Linux 服务器运维的自托管 AI 工作台**

面向 Linux 服务器运维的自托管 AI 工作台：通过 AI Chat 结合主机实时证据排查问题（如磁盘占用），助手提出修复方案但默认不执行，按风险分级经人工审批后由主机上的 Go Agent 执行。功能覆盖主机与集群管理、多主机终端与文件工作区、可视化 runbook 工作流、脚本库与任务中心、定时巡检与审计。通过一键安装脚本以 Docker 栈部署，无默认账号，需配置 AI 模型方可使用 AI 功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Chat 结合主机实时证据排查并生成修复提案，Plan 模式不直接授权修复
- 风险分级派发控制：审批门、主机身份代际围栏、审计追踪
- 可视化 runbook 工作流：脚本、条件、AI 分析、通知与人工审批节点
- 多主机终端/文件工作区、规则引擎自动分组、运营仪表盘与 Game View

## 适用场景

- 排查服务器磁盘/日志等异常并审查 AI 提出的修复方案
- 用可视化 runbook 把巡检与处置流程固化并版本化
- 在一个界面里管理多台主机、集群与脚本任务
- 需要审批留痕与审计的团队运维场景

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  An open-source, self-hosted AI workspace for Linux server operations.
> L43: **Server and Agent.** The Server checks the execution mode, target scope, permissions and required approvals before
> L85: There is no default account. If the CLI is not available yet, use `docker exec easyshell-server cat /secrets/setup_

## 星数曲线

```mermaid
xychart-beta
    title "easyshell-ai/easyshell 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-22"]
    y-axis "stars" 75 --> 126
    line [79, 83, 84, 88, 93, 109, 110, 113, 114, 115, 122]
```

2026-12-02 79 → 2026-12-22 122（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `f2ca0d039c72` · [字段定义](../../DATASET.md)*
