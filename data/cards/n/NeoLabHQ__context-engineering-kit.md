# NeoLabHQ/context-engineering-kit

⭐ 1,917 · TypeScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/NeoLabHQ/context-engineering-kit) · [官网](https://neolab.gitbook.io/cek) · 组织维护

**提升编码 agent 输出质量的 Claude Code 技能/插件集**

为 Claude Code、OpenCode、Cursor、Gemini CLI 等编码 agent 提供手工编写的上下文工程插件市场，含反思循环（/reflect、/memorize）、规格驱动开发、子代理开发、代码/PR 审查、TDD、文档等插件，基于 agentskills.io 规范。按插件粒度安装，只加载所需 agents/commands/skills；README 给出各流程的准确率与 token 开销对照表，并注明其指标来自生产项目一年以上的实际使用。hook 自动反射功能需安装 bun。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 插件市场按需安装，各插件只加载自身 agents/commands/skills
- 多代理代码/PR 审查插件，含 bug-hunter、code-quality-reviewer 等专门代理
- 提供各 agent 使用流程的准确率与 token 开销对照数据
- 基于 Self-Refine、Reflexion、Agentic Context Engineering 等论文技术

## 适用场景

- 让编码 agent 在复杂改动中减少遗漏需求与幻觉
- 为团队 PR 审查接入多专门代理的自动审查命令
- 按规格驱动或子代理流程组织大型任务的 agent 开发

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L11: # Context Engineering Kit
> L13: A hand-crafted collection of advanced context engineering techniques and patterns with minimal token footprint, foc
> L15: The marketplace is based on prompts our company's developers have used daily for a long time, supplemented by plugi

## 星数曲线

```mermaid
xychart-beta
    title "NeoLabHQ/context-engineering-kit 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1864 --> 1921
    line [1868, 1871, 1873, 1875, 1878, 1884, 1889, 1890, 1892, 1894, 1895, 1900, 1903, 1904, 1907, 1908, 1912, 1914, 1915, 1914, 1916, 1915, 1917]
```

2026-12-03 1,868 → 2027-01-01 1,917（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `bd0eddaca47c` · [字段定义](../../DATASET.md)*
