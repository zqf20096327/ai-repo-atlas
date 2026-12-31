# JosephHampton/awesome-gemini-cli-subagents

⭐ 173 · Shell · CC0-1.0 · 推送 2026-12-28 · [GitHub](https://github.com/JosephHampton/awesome-gemini-cli-subagents) · [官网](https://josephhampton.github.io/awesome-gemini-cli-subagents/) · 个人维护

**为 Gemini CLI/Antigravity CLI 提供子代理预设清单**

面向 Gemini CLI 与 Antigravity CLI 子代理机制的策展仓库：收录百余个 Markdown 格式的子代理定义，每个包含系统提示、工具范围与输出规范，覆盖代码审查、安全审计、测试、DevOps、数据/AI 与 19 种语言专家等类别。每个子代理同时提供两种 CLI 格式并在变更时自动验证。通过 curl 脚本或 git clone 安装到用户级或项目级目录，主代理将工作委派给对应专家子代理。注意标题处数量表述不一致（81 与 104）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个子代理为单一 Markdown 文件，含系统提示、工具范围与守则
- 同时提供 Gemini CLI 与 Antigravity CLI 两种格式并经 CI 验证
- 工具范围隔离：审查/审计类子代理无文件写入权限
- 一条 curl 命令安装，支持用户级与项目级两种路径

## 适用场景

- 让主代理把代码审查、安全审计委派给专职子代理
- 按语言/框架挑选专家子代理辅助日常开发
- 为团队统一配置一套子代理提示词库

## 场景标签

`精选清单` `编码 Agent` `多智能体` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L19: Gemini CLI and Antigravity CLI both support **subagents**: specialist AI coding assistants the main agent delegates
> L21: This repo is a curated, open-source library of production-ready subagents. Every agent is a single Markdown file wi
> L62: ## 📚 The collection

## 星数曲线

```mermaid
xychart-beta
    title "JosephHampton/awesome-gemini-cli-subagents 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 131 --> 176
    line [134, 138, 140, 142, 146, 147, 149, 148, 149, 151, 153, 155, 157, 158, 157, 161, 163, 162, 165, 168, 169, 171, 173]
```

2026-12-02 134 → 2026-12-31 173（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `3d44d215e649` · [字段定义](../../DATASET.md)*
