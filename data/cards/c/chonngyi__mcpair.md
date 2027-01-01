# chonngyi/mcpair

⭐ 3 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/chonngyi/mcpair) · [官网](https://chonngyi.github.io/mcpair/) · 个人维护 · 中文 README

**核验 LLM 生成的蒙特卡罗输运输入文件与计分定义的工具库**

针对 Geant4、FLUKA、PHITS 三种粒子输运程序，对 LLM 生成的输入文件做输运前核验：分离有效设置、声明准确性、任务一致性、跨程序关系四项判定，追溯 USRYIELD 与 T-Cross 计分错误，并离线复现 Geant4–FLUKA 中子产额比较（800 MeV 薄铁/铅、107 MeV 阻停铅）。Kyoto 示例仅用 Python 标准库即可运行，存档检查无需模型调用；薄铁产额复现需 Python 3.13 与 NumPy。面向粒子物理科研人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四判定内核：有效设置、声明准确性、任务一致性、跨程序关系
- Kyoto 检查仅依赖 Python 3.10+ 标准库，复现无需输运程序安装
- 追溯 FLUKA USRYIELD 计分缺陷（20.534 mb 交叉截面归一化）与 PHITS T-Cross 轴选择错误
- 支持 Codex CLI 等命令行编码代理运行相同的离线检查命令

## 适用场景

- 核验 LLM 生成的粒子输运输入是否满足共享任务规范
- 复现存档的 Geant4/FLUKA 中子产额比较结果
- 在运行生产计算前排查输运输入的计分定义错误

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: MCPair checks the physics settings and tally definitions in LLM-generated particle transport inputs against a shared
> L63: Keeping these four verdicts separate gives an unambiguous rule before running production histories: retain conformi
> L69: The archived LLM input-generation and review experiments used `gpt-6.1-sol` (high reasoning effort) in Codex CLI. R

## 星数曲线

```mermaid
xychart-beta
    title "chonngyi/mcpair 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `0a546e0899e3` · [字段定义](../../DATASET.md)*
