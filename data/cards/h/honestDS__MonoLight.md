# honestDS/MonoLight

⭐ 28 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/honestDS/MonoLight) · 个人维护 · 中文 README

**自托管 AI 助手：以 IM 交互执行命令、编辑文件与自动化任务**

自托管的通用自主 Agent 运行时：可执行命令、管理交互终端、读写本地文件、联网检索、并行分派子代理及后台/定时任务。安全机制上采用双模型架构——提行动作的 AI 与独立配置的审计模型分离，后者对指定工具调用打分，高风险操作需用户在 Web 仪表盘或微信中批准。支持跨会话长期记忆、私有文档知识库（向量检索与重排）、技能包共享，主/摘要/记忆/审计/图像生成可分配不同模型并按优先级与权重路由。要求 Python 3.13+，主模型须支持原生 Tool Calling。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提案 AI 与风险审计 AI 分离，指定工具调用执行前评分
- 微信扫码接入，可远程派发任务并审批高风险操作
- Web 仪表盘 + 通知中心 + 三类 Worker 进程的运行架构
- 多模型分角色配置并按优先级与权重路由

## 适用场景

- 让 AI 助手代为执行命令、编辑文件并自动交付结果
- 需要人工审批高风险文件/命令操作的安全执行环境
- 在微信中随时派任务、收结果、批审批
- 基于私有文档的知识库问答

## 场景标签

`AI 助手` `Agent 记忆` `文档问答` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7: **A self-hosted AI assistant for running commands, editing files, and automating tasks.**
> L13: MonoLight separates **the AI that proposes actions from the AI that reviews their risks**. When you configure an au
> L33: - **Parallel, background, and scheduled work**: MonoLight makes a checklist for complex tasks, can delegate work to

## 星数曲线

```mermaid
xychart-beta
    title "honestDS/MonoLight 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-25"]
    y-axis "stars" 23 --> 30
    line [24, 25, 26, 29, 28, 28]
```

2026-11-26 24 → 2026-12-25 28（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `2ee5b632dea8` · [字段定义](../../DATASET.md)*
