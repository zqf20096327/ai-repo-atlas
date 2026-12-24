# kahliburke/KaimonSlate.jl

⭐ 42 · Julia · MIT · 推送 2026-12-16 · [GitHub](https://github.com/kahliburke/KaimonSlate.jl) · [官网](https://kahliburke.github.io/KaimonSlate.jl/dev/) · 个人维护

**响应式 Julia 笔记本：跨机分布式执行单元格并内建 AI 助手**

面向 Julia 用户的响应式笔记本工具：单元格构成依赖图（DAG），改动值或控件后仅下游单元格重算；单元格可标记 region 在远程机器（GPU/大内存/云主机）上运行，数据经加密内容寻址通道自动传输。输出以交互方式流式渲染到浏览器（CairoMakie、ECharts、可排序表格等），昂贵单元格按内容寻址缓存。内建 AI 代理以普通单元格形式改写 .jl 文件，可在 Claude 或本地模型上运行，需 Kaimon 扩展才可用；standalone 模式下无代理功能。需 Julia 1.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单元格按依赖图增量重算，并作为跨机执行计划自动分发
- AI 代理直接向 .jl 写入单元格，支持 Claude 或本地模型（需 Kaimon）
- DAG 面板可视化单元格状态、耗时与每格运行机器
- 发布为网站（GitHub Pages/Cloudflare/Netlify/S3/R2）并可导出 PDF/HTML/自包含 .jl

## 适用场景

- 编写需要分布式或远程 GPU 执行的 Julia 数据分析笔记本
- 制作带滑块等控件的交互式图表与演示幻灯
- 将笔记本发布为网站并归档 DOI 以便复现

## 场景标签

`数据分析` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L10: A reactive Julia notebook for ambitious work. Cells can run across several machines, large live output stays intera
> L34: The agent edits the notebook by writing cells into the same `.jl` you edit. Ask it to add a control, draw a plot, o
> L115: - **Standalone** — `slate --own my_analysis.jl` runs the hub in-process, no Kaimon required. Cells, widgets, figur

## 星数曲线

```mermaid
xychart-beta
    title "kahliburke/KaimonSlate.jl 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 36 --> 43
    line [37, 38, 39, 40, 41, 42, 42]
```

2026-11-25 37 → 2026-12-24 42（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c963b9f86f77` · [字段定义](../../DATASET.md)*
