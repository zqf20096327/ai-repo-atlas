# Fission-AI/OpenSpec

⭐ 76,539 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Fission-AI/OpenSpec) · [官网](https://openspec.dev/) · 组织维护

**为 AI 编码助手提供规格驱动开发工作流的 CLI 工具**

OpenSpec 通过 CLI（openspec init/update）在项目中建立 specs/changes 目录结构，让人类与 AI 编码助手在写代码前先就 Markdown 格式的规格（含需求与场景）达成一致。以技能（skills）形式向 30+ AI 编码工具暴露 /openspec-explore、/openspec-propose 等命令，支持通过 profile 配置扩展工作流，支持 Stores 跨仓库共享规划（beta）。安装途径包括独立安装脚本、npm、Homebrew，需 Node.js 22.20.0+（npm 方式）。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.2 天,年发版 39,147 位贡献者
- 涨星:近 1 天 **+140**(自 20261016 起算)
- 安装:npm 包 `@fission-ai/openspec` 月下载 2,842,320
- 平台:MACOS / LINUX / WEB · 协议:—

## 能力要点

- 提供 CLI 初始化并生成规格目录（openspec init）
- 以 skills 形式兼容 30+ AI 编码工具
- Stores 支持跨仓库共享规格（beta）
- 匿名遥测可通过配置或环境变量关闭

## 适用场景

- 在 AI 写代码前与助手对齐需求规格
- 团队把规格存放在独立仓库供多个代码仓库引用
- 用 /openspec-explore 探索和梳理待实现的功能

## 场景标签

 · 领域:开发者工具/软件工程

## 证据(README 行号)

> L123: AI coding assistants are powerful but unpredictable when requirements live only in chat history. OpenSpec adds a l
> L128: - **Use your tools** — works with 30+ AI assistants via skills
> L100: Both are in the default profile. If you want the expanded workflow (`openspec-new-change`, `openspec-continue-chan

## 星数曲线

```mermaid
xychart-beta
    title "Fission-AI/OpenSpec 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 74051 --> 76765
    line [74277, 74538, 74627, 74725, 74798, 74860, 74913, 75000, 75091, 75185, 75272, 75344, 75422, 75464, 75568, 75722, 75810, 75891, 75938, 75981, 76103, 76254, 76342, 76421, 76473, 76539, 76539]
```

2026-11-08 74,277 → 2026-12-08 76,539（+2,262）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `7f291db7f79b` · [字段定义](../../DATASET.md)*
