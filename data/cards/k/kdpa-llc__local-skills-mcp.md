# kdpa-llc/local-skills-mcp

⭐ 43 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/kdpa-llc/local-skills-mcp) · 组织维护

**让任意 MCP 客户端加载本地技能文件的 MCP 服务器**

一个通用 Model Context Protocol 服务器，把本地文件系统中的 SKILL.md 技能暴露给任意 MCP 兼容客户端（Claude Code/Desktop、Cline、Continue.dev、自定义 agent）。技能仅加载名称/描述（约 50 tokens），通过 get_skill 按需加载全文，另有 validate_skill 校验格式、evaluate_skill 评估触发可靠性。支持多目录聚合与优先级覆盖、热重载、内置 skill-creator 创作辅助。需 Node.js 22+，经 npm 全局安装或源码构建。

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

- 技能懒加载：初始仅占约 50 tokens/skill，get_skill 按需取全文
- 三工具 API：get_skill / validate_skill / evaluate_skill
- 多目录自动聚合与优先级覆盖，支持 $SKILLS_DIR 自定义路径
- 热重载：新增/编辑/删除技能即时生效，无需重启

## 适用场景

- 在多个 MCP 客户端间复用同一套本地技能库
- 把已有 ~/.claude/skills 技能扩展到其他 agent
- 离线管理团队共享的技能提示词库

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L34: A **universal** Model Context Protocol (MCP) server that enables **any LLM or AI agent** to access expert skills fr
> L55: - **✨ Focused API** - Three tools: `get_skill` to load one, `validate_skill` to check a SKILL.md, `evaluate_skill` 
> L74: ### 2. Configure MCP Client

## 星数曲线

```mermaid
xychart-beta
    title "kdpa-llc/local-skills-mcp 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-10", "2026-11-13", "2026-11-30", "2026-12-04"]
    y-axis "stars" 39 --> 44
    line [40, 41, 42, 43, 43]
```

2026-11-01 40 → 2026-12-04 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `31db4c8cae21` · [字段定义](../../DATASET.md)*
