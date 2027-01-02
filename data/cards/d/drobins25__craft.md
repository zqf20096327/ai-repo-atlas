# drobins25/craft

⭐ 87 · Shell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/drobins25/craft) · [官网](https://darinbuilds.com/projects/craft-platform) · 个人维护

**Claude Code 插件：主导产品问答，规划、构建并测试功能**

作为 Claude Code 插件运行，向开发者提出产品层面的问题并自动处理技术决策；功能以故事（story）和周期（cycle）为单位规划、构建并测试。核心机制包括 Write Gate（在未批准前将 Claude 的文件编辑工具限制为只读）、Decision Memory 决策记录、Taste Engine 将批准的样式固化为 design tokens、基于 playwright-cli 的隐藏浏览器自动点击测试，以及通过 git worktree 并行构建多个功能。安装依赖 Claude Code 的插件市场命令，浏览器检查需另装 playwright-cli。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Write Gate：批准前代码库保持只读，仅门控文件工具、不门控终端命令
- 产品问题集中在单一 artifact 上一次性回答，可整页粘贴回传
- Taste Engine 将批准的修改自动转为 design tokens 并在每次构建前读取
- git worktree 支持多会话并行构建，各会话独立门控

## 适用场景

- 用自然语言描述需求，让插件规划并逐个构建功能
- 对着运行中的页面标注修改意见并实时看到变更落地
- 用隐藏浏览器让 Claude 预先点击测试自己的真实应用
- 在独立 worktree 与分支上并行推进多个功能开发

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: Craft is a Claude Code plugin that asks you the product questions and works out the technical ones. Features get pl
> L27: Claude's Write and Edit tools stay gated until you open a channel: a planned story, an investigated fix, a live twe
> L34: claude plugin marketplace add drobins25/craft

## 星数曲线

```mermaid
xychart-beta
    title "drobins25/craft 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-24", "2027-01-02"]
    y-axis "stars" 73 --> 88
    line [74, 81, 85, 86, 87, 87]
```

2026-12-04 74 → 2027-01-02 87（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `82fa113cb1ce` · [字段定义](../../DATASET.md)*
