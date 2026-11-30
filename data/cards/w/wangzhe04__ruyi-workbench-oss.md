# wangzhe04/ruyi-workbench-oss

⭐ 52 · JavaScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/wangzhe04/ruyi-workbench-oss) · 个人维护 · 中文 README

**给不写代码者的 Windows 本地 AI 工作台，让模型动手办事**

clean-room 实现的 Windows 本地 AI 工作台：接 OpenAI 兼容端点、Anthropic Messages 端点或本机 Claude Code / Kimi Code CLI，执行文件读写、脚本、Office 交接与多 Agent 编排。120 个原生工具、8 套工作流模板、10 种节点角色；五档权限、文件检查点可单条撤销或整轮回滚、NDJSON 审计日志。发布包自带 Node 运行时、零 npm 依赖，解压后双击脚本启动，纯离线可用。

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

- 120 个原生工具与可选 ACC 组件（108 个桌面/Office 工具，OCR+UIA）
- 文件检查点支持单条撤销与整轮回滚，NDJSON 审计时间线
- 8 套多 Agent 模板、10 种节点角色、5 种质量门与可视化画布
- 支持 OpenAI 兼容 / Anthropic Messages / 本机 Ollama、LM Studio 及 Claude Code、Kimi Code 引擎，跨引擎续接上下文

## 适用场景

- 不写代码地整理文件夹、汇总 Excel/PDF、写周报
- 内网或离线环境下让模型只连内网端点办事
- 派一队子代理做带来源的深度调研或代码审计
- 需要每步文件改动可撤销、有审计记录的自动化

## 场景标签

`多智能体` `GUI 自动化` `工作流自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L15: **如意（Ruyi）** 是一个 clean-room 实现的 Windows 本地 AI 工作台。给它一个能用的模型：Anthropic Messages 或 OpenAI 兼容端点（云端 API、内网 vLLM、本机 Olla
> L76: - **不写代码的知识工作者**：整理文件夹、合并 Excel、OCR 扫描件、汇总 PDF、写周报、做汇报大纲、按时提醒。精简模式把术语全换成人话，常用的事有一键任务卡。
> L142: |**引擎：任意模型端点**|OpenAI 兼容端点（Chat Completions 或 Responses API）与 Anthropic Messages 端点（官方或兼容网关），不内置厂商预设；本机 Ollama / L

## 星数曲线

```mermaid
xychart-beta
    title "wangzhe04/ruyi-workbench-oss 星数(近 11 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-30"]
    y-axis "stars" 38 --> 53
    line [40, 41, 42, 43, 39, 48, 49, 50, 51, 52, 52]
```

2026-10-28 40 → 2026-11-30 52（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `c81deb1d7a6b` · [字段定义](../../DATASET.md)*
