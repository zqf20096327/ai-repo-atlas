# mex-memory/mex

⭐ 1,820 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mex-memory/mex) · [官网](https://mexmemory.com) · 组织维护

**面向工程团队：把评审修正沉淀为编码代理可用的规则**

以 npm 全局 CLI 形式安装，运行于仓库内并通过 Git 分支共享的团队记忆工具。`mex learn` 读取 GitHub 拉取请求评审历史，提取评审者反复提出的修正并写成规则，逐条要求引用原文证据并匹配今日代码；`mex note` 保存团队笔记，每次对照代码校验，代码变更导致笔记失效时予以扣留。通过 hooks 向每个新的 Claude Code 与 Codex 会话注入仍成立的规则与笔记。需要 Node.js >=22.17、GitHub 仓库、`gh` 登录及 Claude Code 或 Codex。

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

- 从 PR 评审历史学习规则，逐条要求逐字证据并校验当前代码
- 笔记带代码校验，代码变化使其失效时自动扣留并告知会话
- 通过 Git 分支共享团队规则与笔记，PR 审阅后生效
- mex check / recall 只读无模型调用

## 适用场景

- 把评审者反复口头纠正的问题固化为代理规则
- 新成员的 Claude Code/Codex 会话自动获得团队约定
- 代码变更后防止过时笔记误导代理
- 推送前用 mex check --diff 校验笔记仍成立

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: Your reviewers have already told your coding agent what to do, in pull-request comments it has never read. MEX Deep 
> L22: > **MEX 0.9.0-beta.2.1** has two halves. **Deep Learn** (`mex learn`) turns the corrections in your team's past pul
> L29: Needs Node.js 22.17 or later on Windows, macOS or Linux, plus Claude Code or Codex.

## 星数曲线

```mermaid
xychart-beta
    title "mex-memory/mex 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1792 --> 1822
    line [1796, 1794, 1795, 1797, 1798, 1801, 1807, 1808, 1809, 1811, 1812, 1813, 1816, 1818, 1817, 1818, 1820]
```

2026-11-25 1,796 → 2026-12-24 1,820（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4048724cff67` · [字段定义](../../DATASET.md)*
