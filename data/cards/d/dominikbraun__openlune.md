# dominikbraun/openlune

⭐ 183 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/dominikbraun/openlune) · [官网](https://openlune.io) · 个人维护

**为多 AI 客户端统一声明并配置指令、Agent、技能与 MCP 服务器的工具**

以声明式清单（openlune/manifest.yaml）定义 AI 开发环境，一条清单即可在 Claude Code、Copilot、Grok Build、Codex、Antigravity 等客户端间复用，替代各客户端重复配置、自定义脚本与手动 onboarding。采用 plan/apply 工作流：先预览将安装与配置的内容，经用户确认后生成客户端专属指令文件（如 CLAUDE.md）、带工具权限的 agent 定义、技能，并下载安装 MCP 服务器及其运行时。凭据保存在 OS 凭据存储中，不写入清单或生成配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 YAML 清单声明指令、agents、skills 与 MCP 服务器，多客户端复用
- plan/apply 流程：所有安装与配置需用户确认后执行
- MCP 服务器及其运行时的自动安装与客户端配置
- 凭据存于 OS 凭据存储，不出现在清单或生成配置中

## 适用场景

- 团队在多 AI 客户端间共享统一的 agent 与 MCP 配置
- 新成员加入项目时自动化 AI 开发环境 onboarding
- 消除每个客户端重复维护指令文件的做法

## 场景标签

 · 领域:AI 开发工具链/配置管理

## 证据(README 行号)

> L5: Declare your instructions, agents, skills, and MCP servers in one manifest. OpenLune sets them up in the AI client o
> L12: - **MCP provisioning:** OpenLune installs MCP servers and their runtimes, and configures your client to use them.

## 星数曲线

```mermaid
xychart-beta
    title "dominikbraun/openlune 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-30", "2027-01-01"]
    y-axis "stars" 0 --> 200
    line [4, 33, 44, 57, 69, 159, 162, 172, 178, 179, 180, 181, 182, 183, 183]
```

2026-12-03 4 → 2027-01-01 183（+179）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e4c85043b6c2` · [字段定义](../../DATASET.md)*
