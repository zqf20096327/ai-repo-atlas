# SciQLop/SciQLop

⭐ 30 · Python · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/SciQLop/SciQLop) · [官网](https://sciqlop.github.io/) · 组织维护

**面向空间物理研究者的卫星等离子体数据浏览与标注桌面应用**

基于 PySide6/Qt 的空间物理桌面应用（自称 IDE），用于访问、可视化和标注多任务卫星的就地等离子体测量数据：接入 AMDA、NASA CDAWeb、ESA CSA、SSCWeb 等数据档案，支持滚动缩放式透明下载、事件区间标注与实时协作目录编辑、内嵌 Jupyter 内核与 IPython magic、虚拟产品定义、工作区隔离 Python 环境与插件 App Store。AI 部分为可插拔后端的 Agent 聊天助手，可绘图、取数、运行 notebook 单元格。提供 Windows/macOS/Linux 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拖拽访问 AMDA/NASA CDAWeb/ESA CSA 等档案的数万数据产品
- 图形化事件标注与基于 CRDT 的多用户实时目录协作
- 内嵌 IPython 内核与 JupyterLab，提供 %plot 等一行式 magic
- App Store 热加载社区插件，工作区由 uv 管理隔离环境

## 适用场景

- 浏览和绘制 MMS、Cluster、Solar Orbiter 等任务的等离子体数据
- 为统计分析标注事件区间并多人协作编辑目录
- 在 Jupyter notebook 中脚本化定义虚拟产品和分析数据
- 让 AI 助手代为绘图、取数和检查工作区

## 场景标签

`AI 助手` `科研工具` · 领域:对话与助手

## 证据(README 行号)

> L13: **SciQLop** (**SCI**entific **Q**t application for **L**earning from **O**bservations of **P**lasmas) is a powerful
> L29: - get help from an AI assistant that can plot products, fetch data, and inspect your workspace.
> L111: SciQLop ships an agent chat dock with pluggable AI backends — Claude Code, GitHub Copilot, OpenCode, and

## 星数曲线

```mermaid
xychart-beta
    title "SciQLop/SciQLop 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-27 29 → 2026-12-26 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `ba71e519efbf` · [字段定义](../../DATASET.md)*
