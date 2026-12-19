# github/evals

⭐ 46 · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/github/evals) · [官网](https://aka.ms/evals) · 组织维护

**为 Copilot 定制化提供可重复评测的工具**

GitHub 官方维护的 Copilot 评测插件与扩展集：对 skills（SKILL.md）、custom agents（*.agent.md）和本地 MCP 工具运行可重复测试，用确定性检查与打分 grader 验证结果，通过 Evals Canvas 编写与查看运行证据，并以 experiments 对比有无 skill 或不同版本的输出。以插件形式安装在 Copilot CLI、Copilot App、VS Code、Visual Studio 上，依赖 Node.js、Git 与 @microsoft/vally-cli。源码可用许可（GitHub Limited Use Source License），保存与运行分离、运行需批准并披露 token 成本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对 skills、custom agents、本地 MCP 工具做确定性检查与打分评测
- /eval create 等六条命令与 Evals Canvas 两种编写/查看方式
- experiments 支持有无 skill、skill 版本间的同任务对比
- 可选 copilot-evals MCP server，默认关闭

## 适用场景

- 为自定义 Copilot skill 建立可重复的回归测试
- 对比修改前后 skill 的表现差异
- 团队共享带示例 eval 的插件市场仓库

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Test your GitHub Copilot skills, custom agents, and local MCP tools across
> L21: - **Test your customizations:** verify **skills** (`SKILL.md`), **custom agents**
> L22:  (`*.agent.md`), and **local MCP tools** with deterministic checks and scored

## 星数曲线

```mermaid
xychart-beta
    title "github/evals 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-18", "2026-12-19"]
    y-axis "stars" 11 --> 47
    line [14, 16, 17, 18, 21, 25, 30, 33, 35, 36, 37, 41, 44]
```

2026-11-20 14 → 2026-12-19 44（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `71c83cc4a8fe` · [字段定义](../../DATASET.md)*
