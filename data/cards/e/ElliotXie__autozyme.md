# ElliotXie/autozyme

⭐ 83 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ElliotXie/autozyme) · [官网](https://www.autozyme.com) · 个人维护

**多智能体框架：为科学计算函数生成 CPU 提速补丁**

AutoZyme 是一个自主多智能体框架，用于在普通 CPU 上加速科学软件并保持输出一致。已对 Seurat、Scanpy 等 30+ 包的 45 个函数提供加速：可直接安装 drop-in 替代包（fastmonocle、fastinfercnv 等），或激活预构建补丁，亦可用任意能运行 shell 命令的编码 agent（Claude Code、Codex、Cursor 等）驱动框架为未收录函数生成新补丁，流程分 scaffold、init、validate、iterate、scaling、package 六阶段，单次运行典型耗时 4–10 小时。R 包安装时需编译 C++ 内核。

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

- 提供 drop-in 替代包，保持相同函数、参数与结果
- 预构建补丁通过 activate 机制按需启用
- 由编码 agent 驱动的六阶段自动优化流水线
- 提供 R 与 Python 双语言接口及 dashboard 列出可用补丁

## 适用场景

- 为单细胞分析流程中的耗时函数加速
- 用 agent 流水线为自定义科学计算函数生成优化补丁
- 在不改动现有代码的前提下替换原包获得提速

## 场景标签

`多智能体` `编码 Agent` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: **AutoZyme** is an autonomous multi-agent framework that makes scientific software run faster on ordinary CPUs while
> L67: AutoZyme can also optimize functions it doesn't ship yet, driven by any coding agent that can run shell commands (C

## 星数曲线

```mermaid
xychart-beta
    title "ElliotXie/autozyme 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-21", "2026-12-26"]
    y-axis "stars" 80 --> 84
    line [81, 82, 83, 83]
```

2026-11-27 81 → 2026-12-26 83（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fb5a5870bbbc` · [字段定义](../../DATASET.md)*
