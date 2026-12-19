# ldbumble/taskuary

⭐ 159 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ldbumble/taskuary) · [官网](https://taskuary.com) · 个人维护 · 中文 README

**个人工作台：把邮件、聊天和工单整理成任务清单，由 AI 代理处理后经人工审批发出**

Taskuary 将来自 Gmail、Teams、WhatsApp、GitHub issues 等渠道的消息合并为统一任务列表，按来源、发件人与规则路由：可并入既有任务、自动交给通用或编码代理、留给人处理或归入 FYI。代理可跨消息收集文件、调查差异、起草回复，所有外发需用户逐条审批，自动任务在发件人未知或疑似诱导 AI 时暂扣。支持任务挂起等待特定人员或定时回访、关闭后重开、Game 视图浏览代理工作。Windows 提供安装包，亦可 pip 安装，内置无需账号与 AI key 的演示数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 邮件/聊天/工单统一路由为任务清单，含自动启动、人工移交与 FYI 分流
- 代理产出外发前逐条审批，可撤销已保存的代理权限
- 支持 Claude Code、Codex、Gemini、API 供应商或本地模型作为代理后端
- 代理可挂起等待特定人员或定时回访，延续同一任务上下文

## 适用场景

- 把多渠道客户与同事消息汇总成一个待办清单，由代理起草回复后人工审批发出
- 让编码代理在 GitHub 仓库中自动复现并修复问题、跑测试，再决定是否开 PR
- 审核对账类任务：代理比对数据找出差异并生成解释草稿

## 场景标签

`工作流自动化` `编码 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Taskuary turns email, chats and tickets into one task list.** AI agents can research a request, gather files and d
> L22: |An agent can do the work|General and coding agents have separate auto-start settings. Eligible work can begin whil
> L72: Choose **Claude Code, Codex, Gemini**, an API provider or a local model. Agents run on Windows and macOS. Linux sup

## 星数曲线

```mermaid
xychart-beta
    title "ldbumble/taskuary 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-19"]
    y-axis "stars" 151 --> 160
    line [152, 154, 155, 156, 157, 159]
```

2026-11-20 152 → 2026-12-19 159（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b2ca28db2a06` · [字段定义](../../DATASET.md)*
