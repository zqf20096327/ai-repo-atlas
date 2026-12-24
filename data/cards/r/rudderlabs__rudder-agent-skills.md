# rudderlabs/rudder-agent-skills

⭐ 20 · Shell · MIT · 推送 2026-12-23 · [GitHub](https://github.com/rudderlabs/rudder-agent-skills) · [官网](https://www.rudderstack.com/) · 组织维护

**让 AI 编码代理驱动 RudderStack 全套工具面的技能集与插件市场**

RudderStack 官方发布的 Agent Skills 集合与 Claude Code 插件市场，包含 6 个插件（rudder-core/rudder-cli/rudder-mcp/rudder-terraform/rudder-profiles/rudder-ai-events），教导 AI 编码代理以正确的预检、命令与恢复路径操作 RudderStack 的 CLI、MCP 服务器、Terraform provider、Profiles 与 AI events。支持 Claude Code、Cursor、Cline、OpenCode 等 40+ 代理，亦提供免安装的 AGENTS.md 模板。工具本身的安装（rudder-cli、Terraform 等）由各插件的 setup skill 引导完成。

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

- 6 个插件按领域知识与工具工作流拆分，避免跨插件重复
- 通过 npx skills add 安装到 40+ AI 编码代理
- MCP 连接走浏览器登录，无 token 写入配置文件
- 提供 AGENTS.md 单文件免安装方案与端到端示例工程

## 适用场景

- 在应用中规划并埋点 RudderStack 事件与 tracking plan
- 用 AI 代理管理 RudderStack 资源的 validate→dry-run→apply 循环
- 为已有应用接入 RudderStack AI events 并验证采集
- 审查触及分析埋点的代码变更对 tracking plan 的影响

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: A Claude Code plugin **marketplace** and Agent Skills collection that teaches your AI coding agent how to drive eve
> L39: The Skills CLI installs these skills into Claude Code, Cursor, Cline, OpenCode, and 40+ agents:

## 星数曲线

```mermaid
xychart-beta
    title "rudderlabs/rudder-agent-skills 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-16", "2026-12-24"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-25 19 → 2026-12-24 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5ff303f37825` · [字段定义](../../DATASET.md)*
