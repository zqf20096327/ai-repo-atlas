# qkycir-123/dsh-run2skill

⭐ 111 · TypeScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/qkycir-123/dsh-run2skill) · 个人维护 · 中文 README

**把 DeepSeek Harness 会话经验整理成可复用 Skill 的 DSH 插件**

Run2Skill 是 DeepSeek Harness（DSH）的插件，把用户在会话中向 Agent 传达的纠正、约束和工作流整理成 Skill 草稿，用户审核、提出修改意见或确认后保存到 DSH 默认 Skill 目录，可作用于当前项目或所有项目。长会话通过有界 Pending Window 保留候选经验；默认标准召回，可在插件设置中配置 embedding 服务启用 BM25+向量+RRF+摘要重排的高级召回。草稿在本地管理，脱敏后的对话片段交给当前会话模型分析。支持 Web、Mac 桌面版与 Windows 桌面版，通过 dsh plugin 命令安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话空闲或保存请求时自动生成 Skill 草稿，附对话来源供审核
- 可配置 embedding 服务的高级召回（BM25 + 向量 + RRF + 摘要重排）
- Skill 可保存到当前项目或所有项目，使用 DSH 默认 Skill 目录
- 本地管理草稿，脱敏后片段交当前会话模型分析

## 适用场景

- 把教过 Agent 的工作流程保存下来，下次任务直接复用
- 为不同项目积累各自的约束与纠正经验
- 团队内沉淀经过人工审核的 Agent 使用规范

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: Run2Skill 把你在 DeepSeek Harness（DSH）里教给 Agent 的纠正、约束和工作流，整理成可复用的 Skill。你查看草稿、提出修改意见，确认后保存。
> L35: ## 安装
> L40: dsh plugin --profile web add dsh-run2skill@1.0.0

## 星数曲线

```mermaid
xychart-beta
    title "qkycir-123/dsh-run2skill 星数(近 8 点)"
    x-axis ["2026-10-30", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-26", "2026-11-29", "2026-12-02"]
    y-axis "stars" 103 --> 112
    line [104, 107, 109, 110, 109, 110, 111, 111]
```

2026-10-30 104 → 2026-12-02 111（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `835930a984a4` · [字段定义](../../DATASET.md)*
