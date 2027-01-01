# openteams-ai/whybook

⭐ 17 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/openteams-ai/whybook) · [官网](https://whybook.dev) · 组织维护

**面向数据分析者的 JupyterLab 扩展：以提问驱动探索并追溯结果依据**

Whybook 是一个 JupyterLab 扩展，为 notebook 提供提问式视图：用户拖拽变量/列/绘图区域，系统给出至多 12 个五类问题（描述、数据质量、关联、因果、模型检查），多数由模板直接生成代码并运行，无需模型调用；需要 AI 的问题由用户所选模型生成单元格并给出带引用的回答。每个结果背后的常量、默认值以 chip 展示，问题、选择与假设写入 notebook 元数据；支持 R kernel、并行分支（JEP 91 子 shell）、沙箱 kernel 与数据本地化设置。模板路径完全可用而无需 AI，alpha 阶段特性可能无弃用变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 拖拽/点击数据即给出最多 12 个五类问题，多数走模板无需模型调用
- 结果依赖的常量与默认值以 chip 形式展示在单元格上
- AI 生成代码的单元格有标记，一次点击移除；分支用 kernel 子 shell 并行
- 隐私设置：all-local 模式拒绝所有机器外模型，prompt 中遮蔽密钥

## 适用场景

- 交互式数据分析中追问每个结果的依据与假设
- 在 notebook 里做因果推断类问题并保持可复现元数据
- 不连接远程模型、全程本机完成探索分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L13: Whybook is a JupyterLab extension: a view of a Jupyter notebook for asking questions about data and understanding e
> L81: The questions from templates work with no AI model. Questions marked needs AI, and questions that the analyst types
> L91: Nothing leaves the machine until a remote AI model is connected. With `c.Whybook.way_to_use_models = "all-local"`, 

## 星数曲线

```mermaid
xychart-beta
    title "openteams-ai/whybook 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2027-01-01"]
    y-axis "stars" 13 --> 18
    line [14, 15, 16, 17, 17]
```

2026-12-02 14 → 2027-01-01 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5995f0305a2a` · [字段定义](../../DATASET.md)*
