# E4crypt3d/oh-my-qwen

⭐ 12 · Shell · 推送 2026-04-09 · [GitHub](https://github.com/E4crypt3d/oh-my-qwen) · 个人维护

**为 Qwen Code CLI 装配 12 个子代理与 8 个编排技能的配置包**

通过 Qwen Code 原生子代理机制（~/.qwen/agents/*.md）安装 12 个分工不同的子代理与 8 个 SKILL.md 技能，覆盖任务分解、规划、实现、代码审查、测试、文档、git 操作与前端开发；内置 Context7 与 Grep by Vercel 两个远程 MCP，支持分层 AGENTS.md 上下文注入。依赖已安装的 Qwen Code，经浏览器登录使用 qwen-oauth 免费额度（每日 1,000 次请求）或 DASHSCOPE_API_KEY。install.sh 一键安装，含 doctor 健康检查与卸载脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个专用子代理：任务分解、规划、实现、架构分析、审查、测试等
- 8 个编排技能：ultrawork 并行执行、pipeline 流水线、Ralph Loop 持续推进
- 内置 Context7 文档查询与 Grep by Vercel 公共仓库代码搜索 MCP
- qwen-oauth 免费额度运行，无需 API key；可选 DASHSCOPE_API_KEY 提升限额

## 适用场景

- 让多个子代理并行分解并完成一次重构/测试/文档任务
- 按 explore→planner→implementer→reviewer 流水线做质量门禁开发
- 让 librarian 代理自动拉取库的最新官方文档与示例

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: > Agent orchestration for Qwen Code CLI — adapted from oh-my-openagent.
> L5: Uses Qwen Code's **native subagent system** (`~/.qwen/agents/*.md` with YAML frontmatter) to give you **12 specializ
> L198: 1. **Subagents** are `.md` files with YAML frontmatter (`name`, `description`, `tools`). Qwen Code loads them auto

## 星数曲线

```mermaid
xychart-beta
    title "E4crypt3d/oh-my-qwen 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-21"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-17 12 → 2026-12-21 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `2600387d3798` · [字段定义](../../DATASET.md)*
