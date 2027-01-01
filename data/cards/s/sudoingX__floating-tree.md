# sudoingX/floating-tree

⭐ 10 · Apache-2.0 · 推送 2026-10-01 · [GitHub](https://github.com/sudoingX/floating-tree) · 个人维护

**单文件提示词基准：检验编码 agent 能否搭出 3D 漂浮岛**

仓库只提供一个 FLOATING_TREE.md 提示词文件，不含任何模型生成的代码。将其交给任意编码 agent（前沿模型或本地模型、视觉或纯文本），agent 从空文件夹开始构建 Vite + Three.js 项目，场景含落叶树冠、昼夜循环、8000 根草叶与地精村庄等元素。文件内置模块契约、调色板、12 项验收测试与 Playwright 视觉门禁；通过标准为 12/12 测试通过、冒烟测试无控制台报错。运行需 Node.js 18+ 与 npm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整个基准承载于单个 FLOATING_TREE.md 提示词文件
- 12 项验收测试加 Playwright 视觉冒烟门禁
- 纯文本模型也可评测，所有数值显式写出
- 不附带任何模型构建代码，每次运行从同一文本出发

## 适用场景

- 比较不同编码 agent 对同一提示词的构建能力
- 评测本地或纯文本模型的三维场景生成结果
- 提交自己的构建结果并附测试与硬件信息

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: A one-file prompt benchmark for agentic coding models, by @sudoingX.
> L5: FLOATING_TREE.md is the whole benchmark. Hand it to any coding agent, frontier or local, vision or text-only, and it

## 星数曲线

```mermaid
xychart-beta
    title "sudoingX/floating-tree 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-30", "2027-01-01"]
    y-axis "stars" 5 --> 11
    line [6, 10, 10]
```

2026-10-18 6 → 2027-01-01 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `791e51db226a` · [字段定义](../../DATASET.md)*
