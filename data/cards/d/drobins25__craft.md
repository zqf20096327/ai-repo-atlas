# drobins25/craft

⭐ 87 · Shell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/drobins25/craft) · [官网](https://darinbuilds.com/projects/craft-platform) · 个人维护

**Claude Code 插件：先问产品问题，再规划构建并测试功能**

以 Claude Code 插件形式发布的功能开发编排工具：由插件先提出产品层面问题、推导技术方案，将功能组织为 cycle/story/mockup/decision 流程，并支持生成 mockup、在浏览器中标注、A/B/Dial 对比与 QA 分析。核心机制是 Write Gate——默认封锁 Claude 的 Write/Edit 文件工具，代码保持只读直到用户批准；通过 decision memory 与 taste engine 将批准的设计沉淀为 design tokens 并在后续构建中检查。要求 git 项目并初始化 .craft 目录；浏览器检查依赖 playwright-cli。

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

- Write Gate 默认锁定代码写入，需经 story/fix/tweak 通道开放
- 浏览器内 pin 标注实时生效，不写源码
- taste engine 将批准的设计转为 design tokens 并自动检查
- worktree 并行构建多个功能分支

## 适用场景

- 在 Claude Code 中按批准流程规划并构建新功能
- 对运行中的页面直接标注并生成修改
- 用 mockup 多方案对比确定设计方向后沉淀为 tokens

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: Craft is a Claude Code plugin that asks you the product questions and works out the technical ones. Features get pl
> L34: claude plugin marketplace add drobins25/craft

## 星数曲线

```mermaid
xychart-beta
    title "drobins25/craft 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-24", "2026-12-31"]
    y-axis "stars" 73 --> 88
    line [74, 81, 85, 86, 87, 87]
```

2026-12-02 74 → 2026-12-31 87（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `34df57f5bb8c` · [字段定义](../../DATASET.md)*
