# hexaship/hexaship

⭐ 3 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/hexaship/hexaship) · [官网](https://hexaship.dev) · 组织维护

**给编码 Agent 配的交付流水线：容器内构建测试并开 PR**

Hexaship 以 CLI 和 MCP server 形式运行，为 Claude Code、Codex、Grok 等编码 Agent 提供交付流程：规划、在锁定容器中构建、运行测试、代码审查，最后打开带「回执」的 pull request，列明已检查内容、未检查项与风险，默认等待用户确认后才继续。安全机制包括 rootless podman 容器隔离、无 GitHub/AI 登录、按单次 commit 授权。仅支持 Linux 与 Apple silicon Mac；首次运行需下载约 1.2 GB 容器镜像。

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

- 锁定 rootless podman 容器内构建与测试，无 GitHub/AI 登录、不挂载 home 目录
- 每次交付生成回执：已检查项、失败项、未检查项与风险
- 提供 MCP server（hexaship mcp）与 --json 命令供 Agent 驱动
- 支持自有 gh 登录或自建 GitHub App 两种接入方式

## 适用场景

- 让编码 Agent 改代码后自动在隔离容器中验证并开出 PR
- 需要每份改动附带「检查了什么、没检查什么」的交付记录
- 团队要求 Agent 产出必须经人工批准后才能合并

## 场景标签

`编码 Agent` `代码审查` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A small delivery team for your coding agent. CLI and MCP server for Claude Code and Codex: plans, builds in a locked
> L44: Agents, builds and tests run in rootless podman containers with no GitHub or AI login and none of your home folder.
> L54: Agents: see docs/agents.md to drive Hexaship over MCP (`hexaship mcp`) or the commands with `--json`.

## 星数曲线

```mermaid
xychart-beta
    title "hexaship/hexaship 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e3721ac157b6` · [字段定义](../../DATASET.md)*
