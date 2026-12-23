# qingxueyanshang/qywork-qingyan-harness

⭐ 40 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/qingxueyanshang/qywork-qingyan-harness) · [官网](https://qywork.io) · 组织维护 · 中文 README

**多模型接入、多 Agent 协作的轻量化 Agent 桌面工作台**

以 Agent = Model + Harness 为架构的桌面工作台：模型负责推理，本产品提供工具执行、上下文管理、记忆、技能与任务编排。支持接入 Anthropic Messages、OpenAI Chat Completions、OpenAI Responses 三类协议的服务（含本地模型服务），主/子 Agent 可跨模型组成 DAG 协作，带检查点审查与异步执行。工作台覆盖会话、画布（图像/视频生成）、Office 文档、终端与浏览器。Windows 约 41 MiB 安装包，桌面版免装 Bun/Rust；Office 工具需 Python 与文档库，公式重算与 PDF 导出仅限 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三类接口协议接入多模型服务，主/子 Agent 可用不同模型
- 多 Agent 按依赖组成 DAG，支持异步执行与检查点审查
- 画布批量编排图像、视频与音频生成卡
- Agent 读取、制作与修改 Word、PPT、Excel

## 适用场景

- 在本地工作台中让多个模型分工完成编程任务
- 用画布批量生成角色图、场景图与分镜视频
- 让 Agent 直接制作可编辑的 PPT 与 Office 文档
- 配置 MCP 与技能目录定制领域 Agent

## 场景标签

`多智能体` `视频生成` `图像生成` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **支持多模型接入与多 Agent 协作的轻量化 Agent Harness，源码公开。**
> L5: Agent = Model + Harness。模型负责推理，QyWork 提供工具执行、上下文管理、记忆、技能与任务编排，
> L7: 或组合领域知识、工具和角色，定制自己的 Agent。

## 星数曲线

```mermaid
xychart-beta
    title "qingxueyanshang/qywork-qingyan-harness 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 20 --> 41
    line [21, 23, 27, 28, 29, 30, 31, 34, 37, 38, 40, 40]
```

2026-11-26 21 → 2026-12-23 40（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e35fac7e2f80` · [字段定义](../../DATASET.md)*
