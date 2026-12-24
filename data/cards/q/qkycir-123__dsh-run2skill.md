# qkycir-123/dsh-run2skill

⭐ 101 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/qkycir-123/dsh-run2skill) · 个人维护 · 中文 README

**DSH 插件：把会话中的纠正经验整理成可复用 Agent Skill**

Run2Skill 是 DeepSeek Harness（DSH）的插件，在用户与 Agent 协作过程中收集纠正、约束和工作流指示，在会话空闲或收到保存请求时自动生成 Skill 草稿；用户审核草稿用途、适用范围与来源内容后确认保存，Skill 可存到当前项目或所有项目。长会话用有界 Pending Window 保留候选经验，默认标准召回，可选开启 BM25+向量+RRF+摘要重排的高级召回（需配置 embedding 服务）。对话片段经筛选脱敏后在本地交由当前模型分析。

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

- 会话空闲或保存请求时自动生成 Skill 草稿，人工审核后保存
- 有界 Pending Window 保留候选经验，判断可回读原始证据
- 可选高级召回：BM25+向量+RRF+摘要重排，需配置 embedding 服务
- 支持 Web、Mac 桌面、Windows 桌面三端 DSH 版本

## 适用场景

- 把项目的特定约束（如文案统一用中文）保存为可复用 Skill
- 让 Agent 记住工作流（先核对上游版本再跑兼容性检查）
- 跨项目复用已验证的开发纠正经验

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: Run2Skill 把你在 DeepSeek Harness（DSH）里教给 Agent 的纠正、约束和工作流，整理成可复用的 Skill。你查看草稿、提出修改意见，确认后保存。
> L14: 长会话通过有界 Pending Window 保留候选经验和相关反馈，后续判断可回读原始证据。默认保持标准召回；在 **插件 → Run2Skill → Skill 召回** 中可开启高级召回，配置 embedding 服务后使用

## 星数曲线

```mermaid
xychart-beta
    title "qkycir-123/dsh-run2skill 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-07", "2026-12-16", "2026-12-20", "2026-12-24"]
    y-axis "stars" 100 --> 113
    line [109, 110, 111, 112, 106, 101, 101]
```

2026-11-25 109 → 2026-12-24 101（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6068f8cb14b2` · [字段定义](../../DATASET.md)*
