# SciQLop/SciQLop

⭐ 30 · Python · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/SciQLop/SciQLop) · [官网](https://sciqlop.github.io/) · 组织维护

**为空间物理研究者提供卫星等离子体数据的浏览、绘图与标注**

基于 PySide6/Qt 的桌面应用，定位为原位空间等离子体数据的 IDE：接入 AMDA、NASA CDAWeb、ESA CSA、SSCWeb 等数据档案，支持滚动缩放时的透明下载、事件区间标注与目录编辑（基于 CRDT 的多人实时协作）、内嵌 IPython 内核与 JupyterLab 集成、虚拟产品定义、工作区隔离 Python 环境及内置插件商店。附带 AI 助手（可插拔后端），可绘图、取数与检查工作区。Windows/macOS/Linux 提供安装包，源码经 uv 运行。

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

- 拖放访问 MMS、Cluster、Solar Orbiter 等多个任务的海量数据产品
- 图形化事件标注目录，支持 CoCat 服务器多人实时协同编辑
- 内嵌 IPython 内核与 JupyterLab，提供 %plot、%%vp 等 magic 命令
- AI 助手可插拔后端（Claude Code、GitHub Copilot、OpenCode、Albert）

## 适用场景

- 浏览与绘制多任务卫星等离子体原位测量数据
- 图形化标注事件区间并构建共享事件目录
- 在 Jupyter 中用 Python API 脚本化分析与定义虚拟产品
- 教学中引导学生上手空间物理数据处理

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
    x-axis ["2026-11-22", "2026-12-10", "2026-12-21"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-22 29 → 2026-12-21 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `16750d7b5fcd` · [字段定义](../../DATASET.md)*
