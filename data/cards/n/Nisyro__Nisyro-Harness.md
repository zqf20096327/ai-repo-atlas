# Nisyro/Nisyro-Harness

⭐ 3 · TypeScript · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/Nisyro/Nisyro-Harness) · [官网](https://github.com/Inexplicable-YL/nisyro#readme) · 个人维护 · 中文 README

**本地优先的桌面 Agent 工作区：编辑文件、审查代码、定时任务**

基于 Electron 的桌面应用，围绕项目组织聊天、文件、任务与自动化：项目工作区支持文件浏览、终端、分屏对比与 Git 改动审查（/review 检查工作树与分支差异）；对话层面提供旁问、分叉、压缩、目标推进与子代理并行调查等命令；支持 PDF/Office 文档解析、定时自动化任务（本地调度器）及经 SSH 操作远程主机。模型经 API key 或自定义端点接入，数据与工作区保存在本地。Windows x64 与 Apple Silicon macOS 提供安装包，无 Intel Mac 与 Linux 桌面版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 项目工作区：文件浏览、终端、分屏与 Git 改动/只读审查
- 聊天命令体系：/btw 旁问、/fork 分叉、/compact 压缩、/goal 目标推进
- 子代理并行调查与本地定时自动化任务
- 自定义端点支持 OpenAI Chat Completions/Responses、Anthropic Messages、Gemini API 四种协议

## 适用场景

- 让 Agent 按计划修改本地代码仓库并逐文件审查改动
- 每天定时检查文档中的失效链接并生成报告
- 通过 SSH 在远程 Linux 主机上运行文件操作与命令
- 在对话中对 PDF 图表提问并核对数据

## 场景标签

`AI 助手` `代码审查` `文档解析` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A local-first desktop agent for editing files, reviewing code, and scheduling tasks alongside your chats.
> L63: |Inspect files, run commands, and check a change|Project workspace and Git review|
> L127: |Reach a verifiable outcome|Goal|`/goal Fix broken links, rerun the checker, and list any remaining failures`|

## 星数曲线

```mermaid
xychart-beta
    title "Nisyro/Nisyro-Harness 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `b1b2ead7d6f5` · [字段定义](../../DATASET.md)*
