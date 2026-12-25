# sourceant/sourceant

⭐ 35 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/sourceant/sourceant) · [官网](https://sourceant.ai) · 组织维护

**为 AI 编码代理提供持久记忆与代码审查的开发者工具**

SourceAnt 将代码仓库解析为本地代码图谱（文件、符号、关系），通过 MCP 服务提供给 Claude Code、Codex 等编码代理，覆盖决策/规则等持久知识存储、拉取请求审查、跨仓库审查、需求规格（spec）起草与场景播放、pytest 测试结果与需求的关联核验。核心 MIT 许可、可自托管，另有云端托管版提供团队协作层。通过 shell 脚本安装，无需账号即可在本机运行。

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

- 本地代码图谱 + MCP 服务，供编码代理读取
- 跨仓库审查：追踪一个变更波及的其他仓库
- 需求 spec 与 pytest 测试结果关联核验（sourceant verify --junit）
- 决策与知识记录在图谱中，审查时可检索引用

## 适用场景

- 让 AI 编码代理记住团队的技术决策与 API 约定
- 在拉取请求上自动审查变更是否违反既定需求
- 重命名接口后检查其他依赖仓库是否会受影响
- 将需求规格转化为可在浏览器中逐场景播放的流程

## 场景标签

`代码审查` `知识图谱` · 领域:编码与开发

## 证据(README 行号)

> L41: - **Skills over MCP.** Choose and apply your skills from coding tools that support MCP prompts.
> L91: SourceAnt parses your repositories into one graph and serves it over MCP, so

## 星数曲线

```mermaid
xychart-beta
    title "sourceant/sourceant 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-26 35 → 2026-12-25 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7c704d1ff4fc` · [字段定义](../../DATASET.md)*
