# wangzhe04/ruyi-workbench-oss

⭐ 54 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/wangzhe04/ruyi-workbench-oss) · [官网](https://github.com/wangzhe04/ruyi-workbench-oss/releases) · 个人维护 · 中文 README

**给不写代码者的 Windows 本地 AI 工作台：动手办事、可撤销、可离线**

clean-room 实现的 Windows 本地 AI 工作台，通过 Anthropic Messages / OpenAI 兼容端点、本机 Ollama / LM Studio 或本机 Claude Code CLI 接入模型后，代理可读写文件、跑脚本、操作 Office 与桌面、编排子代理。提供五档权限、文件检查点与单条/整轮回滚、128 个原生工具、8 套多 Agent 模板与 10 种角色、管家线程管理、定时任务、离线语音输入与本地语义检索。以 zip 发布包交付，自带 Node 运行时，零 npm 依赖；桌面控制为可选组件。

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

- 128 个原生工具与可选 109 个桌面控制工具，按只读/修改/执行三级审批
- 文件检查点与对话回溯，改动可单条撤销或整轮回滚
- 8 套多 Agent 模板、10 种节点角色，按节点难度指派模型
- 离线优先：本地语义检索、离线语音输入、纯内网端点可用

## 适用场景

- 一句话让 AI 读 CSV、写报告并把改动回撤到任意一步
- 把文件夹整理、Excel 合并、OCR、周报等日常事务交给管家盯
- 内网/合规团队指向内网模型端点纯离线使用
- 多 Agent 深度调研、代码审计、Bug 定位与技术选型

## 场景标签

`AI 助手` `多智能体` `GUI 自动化` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L19: **如意（Ruyi）** 是一个 clean-room 实现的 Windows 本地 AI 工作台。给它一个能用的模型：Anthropic Messages 或 OpenAI 兼容端点（云端 API、内网 vLLM、本机 Olla
> L69: 市面上的 AI 工具大多是这三类之一：云端聊天应用（只能说）、编程 CLI Agent（给程序员用）、云端自动化 Agent（活在别人的服务器上）。如意占的是它们都没占的位置：**在本机、真动手、可撤销、不写代码的人也能放心用**

## 星数曲线

```mermaid
xychart-beta
    title "wangzhe04/ruyi-workbench-oss 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-12", "2027-01-02"]
    y-axis "stars" 51 --> 55
    line [52, 53, 54, 54]
```

2026-12-04 52 → 2027-01-02 54（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `1eaf7a6452af` · [字段定义](../../DATASET.md)*
