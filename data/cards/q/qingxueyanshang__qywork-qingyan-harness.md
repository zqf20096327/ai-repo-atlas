# qingxueyanshang/qywork-qingyan-harness

⭐ 38 · TypeScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/qingxueyanshang/qywork-qingyan-harness) · [官网](https://qywork.io) · 个人维护 · 中文 README

**多模型多Agent协作的轻量化开源Agent Harness工作台**

QyWork 是一个桌面工作台形态的 Agent Harness：模型负责推理，本产品提供工具执行、上下文管理、记忆、技能与任务编排，集成到本地工作台。支持接入 Anthropic Messages、OpenAI Chat Completions、OpenAI Responses 三类协议的多个服务，主/子 Agent 可用不同模型组成 DAG 协作。模块包括 Skills、Memory、MCP、Plugins、Agent Team。Windows 安装包约 41 MiB，基于 Bun 内核与 Tauri 2 外壳。本地保存数据，登录账号后可用云端模型，Office 工具需 Python 且导出 PDF 仅 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型接入：三类接口协议，主/子 Agent 跨模型跨服务分工
- 多 Agent 组成 DAG：独立上下文、异步执行、检查点审查
- 模块化 Harness：Skills/Memory/MCP/Plugins/Agent Team 可组合
- 画布批量生成图像、视频与音频，支持 Office 文档制作

## 适用场景

- 让多个模型分工完成编程任务并自动验收
- 在画布中批量生成角色图、场景图与分镜视频
- 让 Agent 制作和修改 Word、PPT、Excel 文档
- 配置 MCP、技能与记忆定制领域 Agent

## 场景标签

`多智能体` `Agent 框架` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: **多模型接入、多 Agent 协作的轻量化开源 Agent Harness。**
> L5: Agent = Model + Harness。模型负责推理，QyWork 提供工具执行、上下文管理、记忆、技能与任务编排，
> L100: |画布|在画布中编排图像、视频与音频生成卡及其连线，运行生成、截取视频帧、导出时间线成片；Agent 可新建、读取、修改与运行画布，也可以在会话中直接生成图像、视频与音频。生成模型可配置在自行添加的模型服务下，登录 QyWork

## 星数曲线

```mermaid
xychart-beta
    title "qingxueyanshang/qywork-qingyan-harness 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 20 --> 39
    line [21, 23, 27, 28, 29, 30, 31, 34, 37, 38, 38]
```

2026-11-26 21 → 2026-12-19 38（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `d23c361f8ab0` · [字段定义](../../DATASET.md)*
