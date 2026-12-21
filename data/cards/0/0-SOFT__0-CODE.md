# 0-SOFT/0-CODE

⭐ 22 · JavaScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/0-SOFT/0-CODE) · 组织维护 · 中文 README

**为 Claude Code/Codex/OpenCode 提供自治开发循环的项目框架**

集成到现有项目中的自治开发循环框架：通过项目内 .0-code 目录提供规划、实现、修复、审计与发布所需的九类文档角色、状态管理与内置模板，支持 Claude Code、Codex 和 OpenCode 三种引擎。安装由 agent 会话按 INTEGRATE.md 完成，安装后保留既有代码与文档，写入前报告冲突；提供 doctor 检查、dry-run 升级/卸载/迁移、所有权凭证与备份机制。工具目录含五个默认 MCP server，工具按用户级独立安装。1.x 旧布局的自动迁移需私有的 legacy 配置文件，公开树不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单条循环提示词覆盖研究、实现、修复、审计与发布
- 九个文档角色（STATE/ROADMAP/reports 等）统一置于 .0-code/docs/
- doctor 检查、--dry-run 升级/卸载/迁移与所有权凭证机制
- 默认五个 MCP server（context7/playwright/chrome-devtools/sequential-thinking/memory），无需外部 API key

## 适用场景

- 在现有项目中引入有状态的多步自治开发循环
- 为 Claude Code/Codex/OpenCode 统一管理周期文档与会话日志
- 需要对 agent 框架写入做 dry-run 预览与备份回滚的团队

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: An autonomous development cycle for **Claude Code, Codex and OpenCode**, integrated into an existing project. One cy
> L17: Framework code, configuration, schemas, modules and built-in templates live in **`.0-code/`**. Project-owned cycle 
> L21: Model, reasoning effort and login belong to the owner. Settings resolve as **explicit flags > environment > project

## 星数曲线

```mermaid
xychart-beta
    title "0-SOFT/0-CODE 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-30", "2026-12-02", "2026-12-21"]
    y-axis "stars" 21 --> 24
    line [22, 23, 22, 22]
```

2026-11-22 22 → 2026-12-21 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fcddfa0e637c` · [字段定义](../../DATASET.md)*
