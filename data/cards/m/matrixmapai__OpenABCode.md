# matrixmapai/OpenABCode

⭐ 484 · TypeScript · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/matrixmapai/OpenABCode) · [官网](https://openabcode.com) · 个人维护

**给开发者的编码 agent：按任务类型自动路由到合适模型**

终端编码 agent，按开发任务类型动态选择模型：Google 生态任务路由到 Gemini，代码审查与测试路由到 ChatGPT，其余任务路由到 Claude。通过 /route 面板配置各家族槽位与分类器模型，路由决策写入会话 JSONL 供审计，支持手动覆盖（记录为 veto 反馈）。路由规则、关键词、文件扩展名映射等可在全局或项目级 settings.json 中定制。经托管安装脚本、npm、bun 或 brew 安装；经 Gateway 的路由决策会共享提示词前 2,000 字符（可关闭），默认无内置权限系统，需自行容器化隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按任务类型动态路由：Gemini（Google 生态）/ChatGPT（审查测试）/Claude（其余）
- /route 面板配置家族槽位与分类器模型，路由决策存入会话 JSONL 审计
- 路由规则、关键词、文件扩展名、项目标记均可在 settings.json 定制
- 提供 Gondolin/Docker/OpenShell 三种容器化隔离方案

## 适用场景

- 让不同类型的编码任务自动分配给不同模型家族
- 需要审计每次模型路由决策的团队开发流程
- 在沙箱/容器中隔离运行编码 agent 以限制文件与进程权限

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **OpenABCode** is a coding agent that dynamically routes development tasks to the best-fit model:
> L88: |**@openabcode/ai**|Unified multi-provider LLM API (OpenAI, Anthropic, Google, etc.)|

## 星数曲线

```mermaid
xychart-beta
    title "matrixmapai/OpenABCode 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 482 --> 495
    line [490, 492, 493, 494, 483]
```

2026-12-10 490 → 2026-12-16 483（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `8f0fca3017bd` · [字段定义](../../DATASET.md)*
