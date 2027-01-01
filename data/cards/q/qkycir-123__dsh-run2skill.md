# qkycir-123/dsh-run2skill

⭐ 101 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/qkycir-123/dsh-run2skill) · 个人维护 · 中文 README

**把 DeepSeek Harness 会话经验整理成可复用 Skill 的插件**

以 DSH 插件形式分发，将在 DeepSeek Harness 会话中用户给出的纠正、约束与工作流自动整理为 Skill 草稿，用户审核修改后确认保存，供后续任务复用。长会话用有界 Pending Window 保留候选经验与原始证据；默认标准召回，配置 embedding 后可选 BM25+向量+RRF+摘要重排的高级召回。本地管理草稿，筛选脱敏后交当前会话模型分析；支持 Mac 桌面版、Windows Desktop 与 Web 三种宿主环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话空闲或保存请求时自动生成 Skill 草稿，附对话来源供审核
- 高级召回支持 BM25 + 向量 + RRF + 摘要重排，可配置专用重排服务
- Skill 可保存到当前项目或所有项目，使用 DSH 默认 Skill 目录
- 提供草稿缓存清理与最近 7 天活动查看

## 适用场景

- 把项目特定的开发规范沉淀成可复用 Skill
- 将一次性的纠正和约束自动整理给后续任务使用
- 在团队内复用经过审核的工作流经验

## 场景标签

`Agent 记忆` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L12: Run2Skill 把你在 DeepSeek Harness（DSH）里教给 Agent 的纠正、约束和工作流，整理成可复用的 Skill。你查看草稿、提出修改意见，确认后保存。
> L22: 1. 打开 **左侧栏 → 插件 → Run2Skill**。
> L40: dsh plugin --profile web add dsh-run2skill@1.2.1

## 星数曲线

```mermaid
xychart-beta
    title "qkycir-123/dsh-run2skill 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-16", "2026-12-20", "2027-01-01"]
    y-axis "stars" 100 --> 113
    line [111, 112, 106, 101, 101]
```

2026-12-02 111 → 2027-01-01 101（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `64282ad78e69` · [字段定义](../../DATASET.md)*
