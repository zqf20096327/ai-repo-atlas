# qkycir-123/dsh-run2skill

⭐ 101 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/qkycir-123/dsh-run2skill) · 个人维护 · 中文 README

**DSH 插件：把会话中的经验整理成可复用 Skill**

Run2Skill 是 DeepSeek Harness（DSH）的插件，把用户在对话中教给 Agent 的纠正、约束和工作流整理成可复用的 Skill 草稿；用户审核草稿、提出修改意见或确认保存，支持存到当前项目或所有项目。长会话通过有界 Pending Window 保留候选经验，默认标准召回，可配置 embedding 服务后开启 BM25+向量+RRF+摘要重排的高级召回。通过 dsh plugin 命令安装，支持 Web、Mac 桌面与 Windows 桌面版，本地管理草稿并脱敏后交模型分析。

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

- 会话空闲或保存请求时自动整理经验为可审核的 Skill 草稿
- 可选 BM25+向量+RRF+摘要重排的高级召回（需配置 embedding 服务）
- 每份草稿附对话来源，支持确认/修改/放弃
- Skill 可保存到当前项目或所有项目

## 适用场景

- 把项目中反复纠正过的做法沉淀为可复用 Skill
- 团队约束工作流（如文案语言规范）自动沉淀
- 长会话中保留关键反馈供后续判断回读

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: Run2Skill 把你在 DeepSeek Harness（DSH）里教给 Agent 的纠正、约束和工作流，整理成可复用的 Skill。你查看草稿、提出修改意见，确认后保存。
> L40: dsh plugin --profile web add dsh-run2skill@1.1.1

## 星数曲线

```mermaid
xychart-beta
    title "qkycir-123/dsh-run2skill 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-07", "2026-12-16", "2026-12-20", "2026-12-29"]
    y-axis "stars" 100 --> 113
    line [111, 112, 106, 101, 101]
```

2026-11-30 111 → 2026-12-29 101（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e18a2499e5b9` · [字段定义](../../DATASET.md)*
