# 1250789832phy-dotcom/safedesk

⭐ 21 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/1250789832phy-dotcom/safedesk) · 个人维护 · 中文 README

**本地受控执行代码修改任务的 Agent：分步规划、测试验收后才应用改动**

以 FastAPI 服务加 Web 工作台形式本地运行的 Agent：将代码任务拆为规划、项目上下文检索、注册工具调用、生成候选 diff、人工确认令牌落盘、固定测试执行与独立 Verifier 验收等步骤。文件访问限制在 workspace 内，未注册工具拒绝，测试命令固定且失败如实上报；任务状态含 pass/blocked/failed，不自动重试或回滚。默认 mock planner，可经 OpenAI 兼容 Responses/Chat Completions 协议接入真实模型；检索默认离线哈希向量，可配置远程 Embedding。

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

- 候选改动先出 diff，独立确认令牌后落盘，写前备份可回滚
- 独立 Verifier 验收：默认离线规则核验，可配置独立模型复核需求完成度
- 支持 Responses 与 Chat Completions 双协议原生 Function Calling
- 版本化评测数据集与 CLI 评测，退出码反映通过情况

## 适用场景

- 让模型改代码时限制文件访问边界并要求人工确认 diff
- 对 Agent 输出做固定测试与验收门禁后再发布
- 本地联调检索（RAG）命中与未命中的评测流程

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L3: **一个受控执行代码任务的本地 Agent：规划 → 检索项目上下文 → 调用注册工具 → 生成候选改动 → 人工确认后应用 → 跑固定测试 → 输出验收报告。**
> L31: 任务执行完成后，Planner 的答复先作为候选结果。AgentService 把**原始请求、候选答复、实际工具记录**交给 Verifier；验收阶段看不到 Planner 的计划、检索上下文或对话历史，也不获授任何工具。JS
> L137: 打开 <http://127.0.0.1:8000> 使用 Web 工作台。

## 星数曲线

```mermaid
xychart-beta
    title "1250789832phy-dotcom/safedesk 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-20"]
    y-axis "stars" 18 --> 22
    line [19, 21, 21]
```

2026-11-21 19 → 2026-12-20 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `31acfc6e8943` · [字段定义](../../DATASET.md)*
