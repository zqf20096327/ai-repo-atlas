# eltonsst/postilla.nvim

⭐ 23 · Lua · MIT · 推送 2026-12-08 · [GitHub](https://github.com/eltonsst/postilla.nvim) · 个人维护

**Neovim 插件：像审 PR 一样给 AI agent 写的代码留评审意见并导出**

面向使用 AI 编码 agent 的 Neovim 用户的代码评审插件：通过 :PostillaDiff 打开自上次提交或分支分叉点以来的变更，支持分屏/统一视图、文件面板分组（实现/测试/文档/生成代码），在行、范围或整个文件上撰写注释；完成后将反馈以 revdiff 注解格式复制到剪贴板，供粘贴回 Claude Code、Codex 等 agent 继续迭代。注释持久化在 Neovim state 目录，代码变动后标记并阻止导出过期反馈。不改动文件、不进行 git 暂存/提交、不连接 GitHub。要求 Neovim 0.10+、Git 与剪贴板提供程序。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 行/范围/整文件三级注释，导出为 revdiff 注解格式到剪贴板
- :PostillaDiff 按分支分叉点对比整个分支，含文件分组面板
- 注释随代码行移动保持关联，代码变更后标记并阻断导出
- 会话可恢复，注释存放于 Neovim state 目录，不触碰用户文件

## 适用场景

- 审查 Claude Code / Codex 等 agent 生成的改动并把反馈贴回给 agent
- 像审 PR 一样在 Neovim 内审查整个分支的修改
- 与 agent 多轮迭代时保留结构化的行级评审意见

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: Review the code your agent wrote the way you'd review a pull request, without
> L12: understand. Paste it back into Claude Code, Codex or whatever you use, and
> L201: Postilla is for reviewing what an agent wrote and telling it what to change.

## 星数曲线

```mermaid
xychart-beta
    title "eltonsst/postilla.nvim 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-09", "2026-12-21"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-22 21 → 2026-12-21 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `df86666bb315` · [字段定义](../../DATASET.md)*
