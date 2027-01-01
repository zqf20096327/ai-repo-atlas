# Beovulfo/herd-sdlc

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/Beovulfo/herd-sdlc) · [官网](https://github.com/Beovulfo/herd-sdlc/wiki/Quickstart) · 个人维护

**给 Claude Code/Codex 装的 SDLC 插件：给目标，返回代码加可运行验证证据**

Herd 是面向 Claude Code 与 Codex 的插件，把软件开发流程交给 agent 自动运行：用户给出目标与成功标准，插件拆解为带 shell 检查的准则（exit 0 即通过），按计划执行并输出代码、输出内容、commit SHA 与时间戳等证据，可用 `herd done` 判定完成。核心本体是仅用标准库的小型 Python CLI（Python 3.11+），可选生成 PR（需 gh 与 GitHub 远程）。含默认带守卫钩子的完整版与无钩子版本，支持 herd.toml 配置设计/构建模型与测试命令。README 的对比数据基于其自述 benchmark，样本量小。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以可运行检查（shell 命令 exit 0）作为完成门控，准则原文引用不削弱
- 返回代码加证据：输出、commit SHA、时间戳
- 支持 Sonnet 设计 + Haiku 构建的双模型分工配置与修复路径
- 提供带守卫钩子与无钩子两种发行形态，PR 保持在 draft 直到 CI 绿

## 适用场景

- 在 Claude Code 中用一句话目标驱动 agent 完成带验证的开发任务
- 让生成的 PR 描述自动携带证据，供 CI/评审核验
- 以固定基准任务对比不同模型/插件组合的正确率与成本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: Herd is a plugin for Claude Code and Codex. It is done only when **runnable checks prove the criteria pass** (`herd
> L31: You need Claude Code or Codex, Python 3.11 or newer as `python3`, and a git repository; `herd pr` also needs `gh`. 

## 星数曲线

```mermaid
xychart-beta
    title "Beovulfo/herd-sdlc 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-12 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `fc6941d0c55d` · [字段定义](../../DATASET.md)*
