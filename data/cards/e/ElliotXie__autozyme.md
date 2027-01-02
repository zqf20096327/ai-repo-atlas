# ElliotXie/autozyme

⭐ 85 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ElliotXie/autozyme) · [官网](https://www.autozyme.com) · 个人维护

**用多智能体自动优化科学计算软件并分发加速补丁的框架**

面向生物信息学等科学计算场景的多智能体框架：在普通 CPU 上加速既有 Python/R 科学软件，同时校验输出一致性。当前发布 66 个即插即用加速补丁（38 R + 28 Python）及 4 个独立 R 包，覆盖单细胞基因组、表观基因组、系统发育、空间转录组等领域。使用方式为安装预构建补丁并激活，代码无需改动；对尚未覆盖的函数，可由任意能执行 shell 命令的编程 agent（如 Claude Code、Codex、Cursor）驱动框架自主生成新优化。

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

- 提供 66 个 drop-in 加速器（38 R + 28 Python）与 4 个独立 R 包
- 补丁经 5 组真实数据基准工作负载评估并在隔离沙箱中审查
- R 端 dashboard()/Python 端 python -m autozyme 列出可用补丁
- 支持由外部编码 agent 驱动框架优化未覆盖的函数

## 适用场景

- 单细胞分析流程中替换原包获得提速且不改代码
- 系统发育与表观基因组学工具在 CPU 上加速运行
- 让编码 agent 自动优化自有仓库中的慢函数

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **AutoZyme** is an autonomous multi-agent framework that makes scientific software run faster on ordinary CPUs while
> L122: AutoZyme can also optimize functions it doesn't ship yet, driven by any coding agent that can run shell commands (

## 星数曲线

```mermaid
xychart-beta
    title "ElliotXie/autozyme 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 80 --> 86
    line [81, 82, 83, 85, 85]
```

2026-12-04 81 → 2027-01-02 85（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `76d6a5c57356` · [字段定义](../../DATASET.md)*
