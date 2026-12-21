# grasp-labs/commons

⭐ 4 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/grasp-labs/commons) · [官网](https://aic-project.com) · 组织维护

**面向人与编程 Agent 的 AI Commons 官方材料与插件分发仓库**

由 grasp-labs 发布的 AI Commons 官方资料仓库，将平台技能（skills）以插件形式分发到多种编程 Agent：提供 Claude Code 插件市场一键安装、Codex 原生插件脚本安装，以及可移植的 Cursor/Codex 技能安装脚本（install.py，支持按项目或用户级安装）。仓库还包含面向 Agent 的发现文件（AGENTS.md、llms.txt、llms-full.txt、MCP Registry 的 server.json）与学习材料（书籍、课程、playbooks）。写入操作需要有效凭证、IAM 权限与显式批准。本仓库由受治理的上游源生成，不合并 PR，许可为专有。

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

- 提供 Claude Code 插件市场安装（含 skills、MCP 连接、认证助手与安全钩子）
- install.py 脚本为 Cursor/Codex 安装可移植技能，支持 --project 按项目安装
- 提供 AGENTS.md、llms.txt、llms-full.txt 与 MCP Registry 清单供 Agent 发现
- 附书籍、课程与 playbooks 学习材料

## 适用场景

- 给 Claude Code / Codex / Cursor 等编程 Agent 安装 Commons 技能
- 让 Agent 通过 AGENTS.md 与 llms.txt 了解平台端点与安全规则
- 为团队学习 Commons 平台提供课程与手册材料

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Official AI Commons material for people and coding agents.
> L12: The Claude plugin includes the Commons skills, MCP connection, authentication
> L42: - `AGENTS.md` — Orientation, endpoints, and safety rules for Codex, Cursor, Gemini CLI, and other coding agents


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7a0a363ab158` · [字段定义](../../DATASET.md)*
