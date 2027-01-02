# GaryChen21/unbloat

⭐ 20 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/GaryChen21/unbloat) · [官网](https://pypi.org/project/unbloat/) · 个人维护

**给 AI 编码 agent 压缩上下文的工具：无损折叠加按行取回**

定位为 AI 编码 agent 的"上下文防火墙"：将日志、文件和工具输出折叠成带行索引的摘要，原始内容保存在本地 vault 中，模型可通过 unfold/search 按行号取回原文；在压缩前先计算 5 分钟 prompt cache 的盈亏平衡点。提供多种接入面：Agent Skill（SKILL.md）、MCP server、stdio 代理、模型 API 的 HTTP 代理、CLI 及工具 hooks。自称零必需依赖，需 Python 3.10+。README 亦给出不适用场景：小于约 1k token 的输入、表格聚合类任务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无损折叠：字节精确 UTF-8，摘要为行索引而非总结，可逐行取回原文
- 压缩前计算 prompt cache 盈亏平衡点（checkpoint 命令）
- 多种接入面：Agent Skill、MCP server、stdio 代理、HTTP 代理、CLI、hooks
- README 称不基于模型名或 provider 分支，适配任何 MCP-capable agent

## 适用场景

- 多轮 agent 会话中降低累计输入 token 开销
- 需要在压缩后仍能逐行取回原始日志/代码的场景
- 为支持 MCP 或 skills 的 agent 配置上下文压缩

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Unbloat is a context firewall for AI coding agents. It folds bulky logs, files and tool output
> L11: dependencies.** Works as an Agent Skill (`SKILL.md`), an MCP server, a transparent stdio proxy
> L21: Works with any MCP-capable agent and any OpenAI- or Anthropic-compatible endpoint. Setups in

## 星数曲线

```mermaid
xychart-beta
    title "GaryChen21/unbloat 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2027-01-02"]
    y-axis "stars" 6 --> 19
    line [7, 10, 11, 18, 18]
```

2026-12-20 7 → 2027-01-02 18（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8919096ea574` · [字段定义](../../DATASET.md)*
