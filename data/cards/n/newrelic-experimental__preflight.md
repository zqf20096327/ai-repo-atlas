# newrelic-experimental/preflight

⭐ 72 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/newrelic-experimental/preflight) · [官网](https://newrelic-experimental.github.io/preflight/) · 组织维护

**为 AI 编码助手提供成本追踪、效率评分与反模式检测的可观测性工具**

Preflight 通过 hooks 与 MCP 服务器接入 AI 编码工具，捕获文件读取、编辑、命令执行等工具调用，生成本地实时仪表盘（localhost:7777）、成本追踪（按会话/日/周的美元支出、按模型与缓存分解）、0–100 效率评分及反模式检测（重读、盲改、循环卡住）。默认本地运行不上传数据；可选连接 New Relic 账户获得团队汇总、告警与跨会话历史及 9 个预置仪表盘。安装方式包括 npm、Homebrew、Claude Code 插件与源码。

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

- 通过 hooks + MCP 服务器自动捕获 AI 工具的每次工具调用
- 本地优先：localhost:7777 实时仪表盘，默认不发送数据
- 成本追踪与预算告警、月度支出预测
- 9 个预构建 New Relic 仪表盘（团队视图、安全审计、反模式等）

## 适用场景

- 追踪 AI 编码助手的每会话与每月成本
- 检测 AI 是否陷入重读文件或循环卡住等低效模式
- 团队层面汇总多位开发者的 AI 使用与费用
- 审计敏感文件访问记录

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L16: **Preflight is observability for agentic coding** — the actions, cost, and efficiency of your AI coding assistant a
> L18: **Local-first by design.** Preflight runs entirely on your machine and sends your data nowhere by default. A live d
> L123: ## Works With

## 星数曲线

```mermaid
xychart-beta
    title "newrelic-experimental/preflight 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 66 --> 73
    line [67, 68, 69, 70, 71, 72, 72]
```

2026-11-25 67 → 2026-12-24 72（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1cc6c228aea9` · [字段定义](../../DATASET.md)*
