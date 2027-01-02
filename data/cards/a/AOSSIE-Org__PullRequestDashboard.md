# AOSSIE-Org/PullRequestDashboard

⭐ 10 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/AOSSIE-Org/PullRequestDashboard) · 组织维护

**给维护者分析 PR 重叠与合并顺序的本地 CLI 报告工具**

命令行工具，通过 GitHub CLI 拉取指定仓库的开放 PR，用 sentence-transformers（all-MiniLM-L6-v2）对标题与评审摘要做嵌入并聚类解决同一问题的 PR，再调用 Ollama 本地模型为每组生成冲突解释、建议合并顺序与风险说明，输出两份静态 HTML 报告并自动在浏览器打开；可选 --post-comments 将冲突评论发布回 GitHub，带预览确认与缓存去重。全部运行在本地，无 API 费用；依赖 gh 与 Ollama，Python 3.10+，分组仅基于标题/摘要而非改动文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 嵌入聚类分组 PR，分组阶段无需模型调用
- 本地模型生成冲突解释、优先建议与合并顺序
- 输出 conflicts_tree.html 与 isolated_prs.html 两份报告
- 可选在 PR 上发布/更新冲突评论，带确认与缓存

## 适用场景

- 清理积压的开放 PR，判断哪些解决同一问题
- 确定多个重叠 PR 的合并顺序
- 把冲突警告直接发布到 GitHub PR 页面

## 场景标签

 · 领域:开发者工具/代码分析

## 证据(README 行号)

> L4: **PR Dashboard** is a command-line tool that helps maintainers work through a backlog of pull requests on any GitHub
> L8: * **What:** it fetches the PRs with the GitHub CLI, groups the ones that solve the same problem, and asks a local mo
> L17: * **PR Grouping**: Embeds each PR's title and review summary with sentence-transformers (`all-MiniLM-L6-v2`) and gr

## 星数曲线

```mermaid
xychart-beta
    title "AOSSIE-Org/PullRequestDashboard 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d860cdd5cfd8` · [字段定义](../../DATASET.md)*
