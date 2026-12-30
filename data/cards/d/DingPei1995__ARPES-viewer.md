# DingPei1995/ARPES-viewer

⭐ 18 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/DingPei1995/ARPES-viewer) · 个人维护

**ARPES 实验数据分析程序：从同步辐射原始文件到论文图**

Python/PyQt5 桌面程序，覆盖 ARPES（角分辨光电子能谱）数据流程：浏览 beamtime 测量、动量/k_z 转换与布里渊区叠加、Fermi 边与 MDC/EDC 拟合、自能/曲率/二色等分析、与 Wien2k/VASP/Quantum ESPRESSO/Wannier90 等计算能带对比，以及仿手稿排版的图片导出。读取 12+ 条同步辐射线站格式；每步有自动保存与崩溃恢复。面向同步辐射用户与凝聚态实验研究者；内置 AI assistant 面板生成提示词供 Claude 桌面版/Claude Code 等代理驱动程序，也可经 MCP 桥接。非商业用途许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 SOLEIL/ALS/ALBA/Diamond/MAX IV 等 12+ 条线站文件格式
- 动量转换、Fermi 边与 MDC/EDC 拟合、紧束缚拟合及 DFT/Wannier 对比
- AI assistant 面板生成提示词，Claude 等代理可逐步驱动程序并可暂停接管
- figure composer 按手稿排版导出 PNG/PDF/SVG，派生数据自动保存

## 适用场景

- 把线站原始 ARPES 文件处理成可发表的能带图
- 实验谱与第一性原理计算能带做定量对比
- 让 AI 代理按提示词逐步完成 kz 图对齐、动量转换与作图
- 用合成演示数据学习 ARPES 分析流程

## 场景标签

 · 领域:科研工具/凝聚态物理实验数据分析

## 证据(README 行号)

> L14: A Python/PyQt5 program for ARPES data: browse the measurements of a
> L157: ## An AI agent can drive it
> L174: - **Other routes**: an MCP app (`arpes-viewer-mcp`; with the program

## 星数曲线

```mermaid
xychart-beta
    title "DingPei1995/ARPES-viewer 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-12", "2026-12-30"]
    y-axis "stars" 13 --> 19
    line [14, 15, 17, 18, 18]
```

2026-12-01 14 → 2026-12-30 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ad4036c6f87b` · [字段定义](../../DATASET.md)*
