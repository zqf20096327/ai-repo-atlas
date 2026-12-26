# wangzhe04/ruyi-workbench-oss

⭐ 54 · JavaScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/wangzhe04/ruyi-workbench-oss) · [官网](https://github.com/wangzhe04/ruyi-workbench-oss/releases) · 个人维护 · 中文 README

**面向非程序员与知识工作者的 Windows 本地 AI 办事工作台**

如意是一个 Windows 本地运行的 AI 工作台，单文件后端零 npm 依赖、包内自带 Node 运行时。用户用自然语言交办任务，模型可读写文件、跑脚本、操作 Office、派子代理分工，文件改动留检查点可逐条或整轮撤销。接入 OpenAI 兼容端点、Anthropic Messages 端点、本机 Ollama/LM Studio 或 Claude Code/Kimi Code 命令行，同一线程可换引擎续接上下文。提供管家视角、五档权限、审计日志与定时任务，支持纯离线运行与零遥测。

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

- 128 个原生工具加可选 ACC 桌面组件的 108 个工具，覆盖文件、终端、Git、Office 与桌面操作
- 文件检查点支持单条撤销与整轮回滚，对话可回溯并同步回滚文件
- 多 Agent 编排含 8 套模板、10 种节点角色与班组协作画布，按节点难度指派模型
- MCP 连接器放文件夹即注册，支持技能库、本地语义记忆与隐私代换

## 适用场景

- 不写代码地整理文件夹、合并 Excel、汇总 PDF、写周报
- 一句话发起多 Agent 深度调研并要求带来源
- 内网/离线环境下让模型只连内网端点处理敏感文件
- 跑脚本、审代码、定位 bug 与多方案选型

## 场景标签

`多智能体` `GUI 自动化` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L11: > **把「和模型聊天」变成「让模型替你把事办完」——在你自己的 Windows 电脑上，接上本机或内网模型，离线也能用。**
> L19: **如意（Ruyi）** 是一个 clean-room 实现的 Windows 本地 AI 工作台。给它一个能用的模型：Anthropic Messages 或 OpenAI 兼容端点（云端 API、内网 vLLM、本机 Olla
> L45: **不写代码也能用，全程不需要打开命令行。** 拿到发布包（Full 或 Slim 版的 `Ruyi-<版本>-*.zip`）之后：

## 星数曲线

```mermaid
xychart-beta
    title "wangzhe04/ruyi-workbench-oss 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-12", "2026-12-26"]
    y-axis "stars" 51 --> 55
    line [52, 53, 54, 54]
```

2026-11-27 52 → 2026-12-26 54（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `9c4a81908338` · [字段定义](../../DATASET.md)*
