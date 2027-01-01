# moatazhamada/ai-omni-skills

⭐ 14 · JavaScript · MIT · 推送 2026-11-12 · [GitHub](https://github.com/moatazhamada/ai-omni-skills) · 个人维护

**统一管理 AI 编程工具技能文件的同步 CLI 与 MCP 服务器**

面向同时使用多个 AI 编程工具的用户，将其散落在各工具中的 SKILL.md 技能与指令文件收敛到单一规范存储，再通过软链接、本地 MCP 服务器（暴露 list_skills/read_skill）和按工具格式即时编译的方式同步到各工具。提供 sync/setup/doctor/restore 等核心命令，写入前自动备份、默认 dry-run 预览，并支持 hooks 转译与漏洞扫描。工具自身不包含技能，需用户自备私有技能仓库。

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

- 将多工具技能统一到单一规范存储并一键同步（sync all）
- 本地 MCP 服务器暴露 list_skills/read_skill，支持 stdio 运行
- 同步前自动备份、默认 dry-run 预览，备份 30 天自动清理
- 支持 20+ 工具的指令文件、技能目录与 MCP 配置路径映射

## 适用场景

- 多个 AI 编程工具间同步统一的技能与指令文件
- 新装一个 AI 工具后免去逐个复制配置文件
- 排查孤立的技能文件与失效的软链接
- 扫描技能漏洞并生成使用统计报告

## 场景标签

 · 领域:开发者工具/AI 编程工具链

## 证据(README 行号)

> L15: A CLI + MCP server that takes the skills you've collected across all your AI
> L40: Omni Skills is a single-purpose tool: find all your skills, put them in one
> L86: |**A**|`SKILL.md` skills + shared instructions + MCP server|Symlinks + local MCP server exposing `list_skills` / `r

## 星数曲线

```mermaid
xychart-beta
    title "moatazhamada/ai-omni-skills 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8bdf593b16ef` · [字段定义](../../DATASET.md)*
