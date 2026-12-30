# ElliotXie/autozyme

⭐ 83 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ElliotXie/autozyme) · [官网](https://www.autozyme.com) · 个人维护

**多智能体框架：为科学计算软件生成保持结果的 CPU 加速补丁**

AutoZyme 是一个自主多智能体框架，用于优化科学软件在普通 CPU 上的运行速度并保持结果一致。内置 AutoZyme-Library 提供 54 个即插即用加速包（32 个 R + 22 个 Python），覆盖单细胞基因组学、系统发育、空间转录组学等领域；用户也可安装 CLI，让任意能执行 shell 命令的编程智能体（如 Claude Code、Codex、Cursor）按 scaffold→init→validate→iterate→scaling→package 流程为未内置的函数生成新补丁，每个补丁需在多个真实数据集上通过一致性校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 54 个 drop-in 加速补丁，同名函数同参数同结果
- 支持预构建补丁安装激活，或用编程智能体驱动流程优化新函数
- 每个补丁在多个独立真实数据集上验证并通过一致性检查
- 提供 R/Python 双语言接口与 dashboard 列出可用补丁

## 适用场景

- 在不改动分析代码的前提下加速 Seurat/Scanpy 等单细胞分析流程
- 为自有代码库中运行缓慢的科学计算函数生成优化版本
- 在没有 GPU 的普通 CPU 环境下加速系统发育与结构生物学计算

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **AutoZyme** is an autonomous multi-agent framework that makes scientific software run faster on ordinary CPUs while
> L93: AutoZyme can also optimize functions it doesn't ship yet, driven by any coding agent that can run shell commands (C
> L97: The manager agent runs the whole pipeline for you: it launches workers, waits for them, checks progress every 15 mi

## 星数曲线

```mermaid
xychart-beta
    title "ElliotXie/autozyme 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-21", "2026-12-30"]
    y-axis "stars" 80 --> 84
    line [81, 82, 83, 83]
```

2026-12-01 81 → 2026-12-30 83（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `f9d94d323946` · [字段定义](../../DATASET.md)*
