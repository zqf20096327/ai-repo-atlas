# yempik-ai/cowork-os

⭐ 54 · MIT · 推送 2026-12-14 · [GitHub](https://github.com/yempik-ai/cowork-os) · [官网](https://www.yempik.com/cowork-os) · 组织维护

**为 Claude Cowork 搭建 Markdown 格式团队知识工作区**

一套以 Markdown 文件为核心的开源工作区结构与流程层：包含决策记录、项目状态、下一步行动的文件夹规范，项目指令（系统提示词）、知识转移访谈方法、14 个定时任务模板，以及 Decision Radar、LinkedIn Growth OS、Pipeline、Missions 等模块。无独立运行时与后端，依赖 Claude（Cowork 能力）读写本地文件夹；可通过插件一键安装、引导式配置或手动填写。面向需要让 AI 代理在可审查、团队共有的操作上下文上执行实际业务工作的团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown 文件夹规范承载决策、开放问题、项目状态与下一步行动
- Knowledge Transfer 访谈将隐性经验转为流程、规则与术语表
- 14 个可复用的定时自动化任务提示模板
- 提供插件安装（marketplace）与手动配置两种路径

## 适用场景

- 让 Claude 在长期业务工作流中基于可更正的文件状态工作
- 将员工头脑中的流程知识沉淀为团队共有的知识库
- 用定时任务自动化周报、趋势扫描、决策雷达等例行工作

## 场景标签

`工作流自动化` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L32: `cowork-os` is an open-source company brain workspace for Claude (the agentic capability Anthropic introduced as Cl
> L46: There is no separate runtime or backend. The agent is Claude itself, with the capability Anthropic calls Cowork. co
> L53: The "multiple agents" are separate runs and sub-agents that coordinate through the shared files, not a fleet of ser

## 星数曲线

```mermaid
xychart-beta
    title "yempik-ai/cowork-os 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-12-17", "2026-12-18"]
    y-axis "stars" 53 --> 56
    line [55, 54, 55, 54, 54]
```

2026-11-19 55 → 2026-12-18 54（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `783c00d239fa` · [字段定义](../../DATASET.md)*
