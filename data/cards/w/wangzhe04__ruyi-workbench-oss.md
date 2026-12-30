# wangzhe04/ruyi-workbench-oss

⭐ 54 · JavaScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/wangzhe04/ruyi-workbench-oss) · [官网](https://github.com/wangzhe04/ruyi-workbench-oss/releases) · 个人维护 · 中文 README

**Windows 本地 AI 工作台：让模型动手办事、可撤销、可离线**

clean-room 实现的 Windows 本地 AI 工作台，面向不写代码的知识工作者、进阶工程用户与有内网合规需求的团队。接 Anthropic Messages、OpenAI 兼容端点或本机 Claude Code 后，可读写文件、跑脚本、操作 Office 与桌面、编排子代理，并提供管家视角统一盯线程。关键机制：五档权限、文件检查点与对话回溯、工具三级审批、本机加固与零遥测。发布包自带 Node 运行时，零 npm 依赖，解压即用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 128 个原生工具 + 可选 ACC 组件 108 个桌面/Office 工具
- 8 套多 Agent 模板、10 种节点角色与班组协作画布
- 文件检查点支持单条撤销与整轮回滚，五档安全模式
- OpenAI 兼容 / Anthropic Messages / Claude Code 多引擎，线程中途可切换

## 适用场景

- 一句话让 AI 读 CSV 出结论并写成报告，改动可逐条撤销
- 整理文件夹、合并 Excel、OCR 扫描件、汇总 PDF 等日常事务
- 深度调研、代码审计、Bug 定位等多 Agent 编排任务
- 内网/离线环境下接入自有模型端点办公

## 场景标签

`模型网关` `多智能体` `GUI 自动化` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L19: **如意（Ruyi）** 是一个 clean-room 实现的 Windows 本地 AI 工作台。给它一个能用的模型：Anthropic Messages 或 OpenAI 兼容端点（云端 API、内网 vLLM、本机 Olla
> L69: 市面上的 AI 工具大多是这三类之一：云端聊天应用（只能说）、编程 CLI Agent（给程序员用）、云端自动化 Agent（活在别人的服务器上）。如意占的是它们都没占的位置：**在本机、真动手、可撤销、不写代码的人也能放心用**
> L81: - **不写代码的知识工作者**：整理文件夹、合并 Excel、OCR 扫描件、汇总 PDF、写周报、做汇报大纲、按时提醒。精简模式把术语全换成人话，常用的事有一键任务卡。

## 星数曲线

```mermaid
xychart-beta
    title "wangzhe04/ruyi-workbench-oss 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-07", "2026-12-12", "2026-12-30"]
    y-axis "stars" 51 --> 55
    line [52, 53, 54, 54]
```

2026-12-01 52 → 2026-12-30 54（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `cd3ba10bbaf9` · [字段定义](../../DATASET.md)*
