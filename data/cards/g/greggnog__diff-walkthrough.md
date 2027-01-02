# greggnog/diff-walkthrough

⭐ 3 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/greggnog/diff-walkthrough) · 个人维护

**VS Code 扩展：用你的 AI agent 分步讲解 diff 与 PR，供审查前理解**

VS Code 扩展，调用用户已有的 AI agent（Claude Code 或 VS Code 内模型如 GitHub Copilot）对未提交变更、分支、提交或 GitHub pull request 生成逐步讲解：每步说明改动前后行为、原因与需复核的点，无法解释的改动单独列出。支持在 diff 旁阅读、按行写草稿评论并提交 review；仅支持 github.com，不含 Enterprise Server。目前为早期预览，需自行构建 .vsix 安装，人工验证仅限 Windows，打包文件含非开源的 Claude Agent SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持未提交变更、分支、单个 commit、GitHub PR 四种 walkthrough 命令
- 每步标注原因是引用还是推断，未被解释的改动会被列出
- 按行起草评论并整体提交为一次 review，草稿仅存本地
- 不收集使用数据，只向所选 agent 发送变更相关内容

## 适用场景

- 批准他人 PR 前让 AI 分步讲清每处改动的意图
- 审查同事分支时按行写评论并附上复核要点
- 梳理自己大量未提交改动后再整理提交

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **Understand a code change before you approve it.** Diff Walkthrough uses the AI agent you already have to explain a
> L16: - **Use your own agent.** It works with Claude Code, or a model in VS Code such as GitHub Copilot's. There is no ot
> L30: - VS Code 1.105 or later, and Git

## 星数曲线

```mermaid
xychart-beta
    title "greggnog/diff-walkthrough 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6be8d84b8b99` · [字段定义](../../DATASET.md)*
