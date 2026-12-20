# honestDS/MonoLight

⭐ 28 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/honestDS/MonoLight) · 个人维护 · 中文 README

**自托管 AI 助手：通过网页或微信指挥其执行命令、编辑文件与自动化任务**

自托管的通用自主 Agent 运行时，用户经 Vue 网页面板或扫码接入的微信下发任务；AI 可读写本地文件、执行一次性命令与持久交互终端（Linux/Windows）、联网检索、并行委派子 Agent、后台与定时任务。安全机制上把提议动作的主模型与审查风险的审计模型分离，被标记的调用需人工在面板或微信中批准，无内置沙箱、以服务账户权限运行。多模型按角色分工（主对话/摘要/记忆/审计/图像生成），支持 OpenAI 与 DeepSeek API 格式并从 OpenRouter 拉取模型列表。Python 3.13+，前端已预构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提议动作的模型与审查风险的审计模型分离，被标记调用需人工批准
- 跨会话长期记忆与私有文档知识库（向量检索+重排序）
- 并行子 Agent、后台与定时任务，完成后推送结果
- 网页面板与微信双入口：扫码接入即可派任务并审批高风险操作

## 适用场景

- 用微信远程给自托管助手派任务并审批删除等高风险操作
- 让 Agent 并行跑长任务、构建调试，完成后自动推送结果
- 上传内部文档做检索问答，记忆跨会话延续偏好

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L7: **A self-hosted AI assistant for running commands, editing files, and automating tasks.**
> L13: MonoLight separates **the AI that proposes actions from the AI that reviews their risks**. When you configure an au
> L39: - **Web dashboard and WeChat access**: The Vue dashboard includes chat, approvals, model configuration, knowledge b

## 星数曲线

```mermaid
xychart-beta
    title "honestDS/MonoLight 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-28", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 23 --> 30
    line [24, 25, 26, 29, 28, 28]
```

2026-11-21 24 → 2026-12-20 28（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1cb4dd37efaf` · [字段定义](../../DATASET.md)*
