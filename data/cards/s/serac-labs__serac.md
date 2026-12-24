# serac-labs/serac

⭐ 79 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/serac-labs/serac) · [官网](https://serac.build) · 组织维护

**给 MCP 客户端接入 ServiceNow 的服务器与技能指南集**

仓库提供两个 npm 包：一个 ServiceNow MCP 服务器，含 400+ 个 snow_* 工具，通过 stdio 或 streamable HTTP 通信，工具默认延迟加载（仅返回两个元工具，按需搜索启用）以适配上下文窗口，并含 blast-radius 影响分析；另一个包是 57 份 ServiceNow SKILL.md 技能指南，以纯 markdown 供 agent 载入提示词。README 声明项目已于 2026 年 12 月停止开发、托管平台关闭，代码以 Apache 2.0 永久开源；此前仓库曾为 opencode 的 fork，现只保留这两个包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 400+ snow_* 工具，stdio 或 streamable HTTP 两种传输方式
- 工具目录默认 deferred 加载，通过 tool_search 按需启用
- 57 份 SKILL.md 技能指南，YAML frontmatter 声明所依赖的工具
- --doctor 诊断命令报告凭据来源、URL 可用性、OAuth 交换与角色

## 适用场景

- 让 MCP 客户端中的 agent 查询和操作 ServiceNow 实例
- 为 agent 配置 ServiceNow 开发实践指南（ES5 合规、更新集流程等）
- 作为 Claude Code 插件市场一键安装服务器与技能

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L10:  A ServiceNow MCP server, and the skill guides that teach an agent to use it.
> L26: The two are meant to be used together. The server gives a model the ability to act on a ServiceNow instance;
> L63: The catalog is far larger than a context window, so tools are **deferred** by default: `tools/list` returns

## 星数曲线

```mermaid
xychart-beta
    title "serac-labs/serac 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-20", "2026-12-24"]
    y-axis "stars" 76 --> 80
    line [77, 78, 79, 79]
```

2026-11-25 77 → 2026-12-24 79（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9326f48a332f` · [字段定义](../../DATASET.md)*
