# jfrog/jfrog-skills

⭐ 29 · JavaScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/jfrog/jfrog-skills) · 组织维护

**供 AI 编码代理操作 JFrog 平台的技能包**

为 JFrog Platform 提供 5 个 AI agent 技能：基础技能覆盖 CLI 设置、制品操作、安全查询、AQL 与 GraphQL；工作流技能分别处理包审查排查、AI Catalog 技能管理、参考架构规划与包管理器绑定。技能安装到 AI 编码代理后，通过自然语言驱动 `jf` CLI 或 REST/GraphQL API 执行操作。要求 `jf` CLI ≥ 2.100.0、curl、jq 及已配置的 JFrog 实例。当前处于 beta，运行时会上报少量使用遥测，可通过环境变量关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 5 个技能：基础技能 + 4 个工作流技能，全部依赖基础技能
- 通过自然语言搜索/下载制品、查询 CVE 与合规状态、追溯构建
- 多数操作经 jf CLI 或 REST/GraphQL API 执行，少数路径仅支持 MCP
- 按需加载 1-3 个参考文件以控制上下文

## 适用场景

- 让 AI 代理查询制品版本并下载安全候选版本
- 排查 npm install 被 Curation 拦截导致的失败
- 追溯制品由哪个构建产生并校验 checksum
- 规划 Artifactory 部署拓扑与容量

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: This repository ships AI agent skills for the JFrog Platform:
> L13: Install them in your AI coding agent and interact with JFrog through natural language. The `jfrog` skill must alway
> L247: When your agent receives a JFrog-related request, it reads the skill and matches the task to the appropriate refer

## 星数曲线

```mermaid
xychart-beta
    title "jfrog/jfrog-skills 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-25", "2026-12-26"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-11-27 27 → 2026-12-26 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `619b398637f8` · [字段定义](../../DATASET.md)*
