# DaizeDong/self-evolve

⭐ 27 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/DaizeDong/self-evolve) · [官网](https://daizedong.github.io/projects/) · 个人维护 · 中文 README

**给维护者改进 skill 或 Git 仓库并在接受变更前评估的 Claude Code skill**

以 Claude Code skill 形式分发的自我改进工具：在独立 Git worktree 中对目标 skill 或仓库打补丁，先固定评估标准，再逐项对比修改前后的测试结果或可独立验证的事实；此前通过的测试失败会被拒绝，结果不变的变更进入人工评审，接受后保存快照供检查合并。要求仓库有 pytest 测试或可验证事实，运行评估需 Git、Python、fleet-guards 和一个私有伴生仓库，模型提案还需 llmcall。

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

- 在独立 Git worktree 中打补丁，配对对比测试/事实结果后再接受
- 预固定评估标准；已通过的测试失败即拒绝，无变化进人工评审
- 真实运行仅写入私有伴生仓库 self-evolve-config，worktree 走机器本地的可丢失目录
- 同一仓库提供插件安装、skills CLI 安装与源码三种方式

## 适用场景

- 迭代改进已有的 Claude Code skill 并在采纳前验证修改
- 对有 pytest 覆盖的仓库自动化做带评估的变更循环
- 把测试结果不变的改动转入人工评审队列

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L5: A Claude Code skill for maintainers who want to improve an existing skill or Git repository and evaluate changes bef
> L13: Use self-evolve when your repository has pytest tests or produces facts you can verify independently. It fixes the 
> L42: The Claude Code command requires version 2.1.275 or later. Running evaluations requires Git, Python, fleet-guards a

## 星数曲线

```mermaid
xychart-beta
    title "DaizeDong/self-evolve 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-24 27 → 2026-12-23 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d6b4ba499819` · [字段定义](../../DATASET.md)*
