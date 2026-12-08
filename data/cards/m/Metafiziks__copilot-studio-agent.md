# Metafiziks/copilot-studio-agent

⭐ 9 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Metafiziks/copilot-studio-agent) · 个人维护

**给 M365 用户提供基于 SharePoint 文档的权限感知问答 Agent**

以代码定义并用一条脚本开通的 Microsoft Copilot Studio Agent：从用户自己的 SharePoint 文档检索并以带引用的方式回答，检索按登录用户身份执行，站点权限与敏感标签决定可见范围；支持每用户跨会话记忆。开通流程创建环境、站点并上传文档，评估由 HHEM 与 LLM judge 在 CI 中打分。限制：每个用户需带 SharePoint 的许可证；模型与记忆由 Copilot Studio 托管，按用量计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条脚本幂等开通环境、站点与 Agent（git clone + provision.sh）
- 检索以登录用户身份运行，按站点权限与加密敏感标签做每用户裁剪
- CI 内评分评估：HHEM 忠实度、LLM judge、引用召回、记忆召回
- 对话导出到 Application Insights，含每文档的 ExecuteTool span

## 适用场景

- 在企业 M365 租户内搭建基于 SharePoint 文档的问答 Agent
- 按用户权限限制不同人可见的知识范围（protected mode）
- 为 Agent 回答建立带打分门槛的自动化评估流水线

## 场景标签

`RAG` `文档问答` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A **Microsoft Copilot Studio** agent over your own SharePoint documents, defined as code and
> L4: provisioned with one script. Ask a question, get an answer with cited source files, drawn only from
> L28: The agent runs entirely inside Copilot Studio: there is no code to host. It is a **harness-type agent**

## 星数曲线

```mermaid
xychart-beta
    title "Metafiziks/copilot-studio-agent 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-12-07 9 → 2026-12-08 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7f35c7f36d42` · [字段定义](../../DATASET.md)*
