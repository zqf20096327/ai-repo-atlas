# dennishavermans/agentfile

⭐ 14 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/dennishavermans/agentfile) · [官网](https://www.npmjs.com/package/@agentfile/cli) · 个人维护

**审计仓库已有的 AI agent 配置文件，找出其中问题**

读取仓库中已存在的 AI agent 配置（AGENTS.md、CLAUDE.md、.claude/、.cursor/、copilot-instructions、.mcp.json 等），归一化为带来源的统一模型后进行诊断：检查规则漂移与重复、引用失效、MCP 服务器加载失败、权限过度、上下文开销等，共九个子命令分项覆盖（doctor/context/audit/adopt/check/validate/lint/compile/eval）。全程确定性运行：无模型、无网络、不执行发现的任何内容；输出带稳定诊断码，支持文件内注释式豁免，可在 CI 与 pre-commit 钩子中作门禁。需 Node.js >=22。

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

- 九个子命令覆盖配置盘点、影响范围追踪、安全审计、单一来源迁移与一致性校验
- 确定性运行：无模型、无网络、不执行发现的 hooks/skills/MCP 配置
- check 全量运行约 140 ms，可作 pre-commit 钩子
- check 退出码非零可门禁 CI，doctor 支持 JSON 输出

## 适用场景

- 多平台 AI 编码工具共存时检查规则文件是否漂移或互相矛盾
- 在 CI 中校验 agent 配置、SKILL.md 与 MCP 服务器声明
- 审计 hooks、skills 与权限规则是否授予超出预期的能力
- 将多份配置合并为单一来源并生成其余平台文件

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: > Find what is wrong with the AI agent configuration your repository already has.
> L7: `agentfile` reads them as they are and tells you what is wrong.
> L49: Everything is deterministic: no model, no network, same tree in, same findings out. Every finding carries a stable 

## 星数曲线

```mermaid
xychart-beta
    title "dennishavermans/agentfile 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-16", "2026-12-31"]
    y-axis "stars" 11 --> 15
    line [13, 12, 13, 14, 14]
```

2026-12-01 13 → 2026-12-31 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `78f1c062ec59` · [字段定义](../../DATASET.md)*
