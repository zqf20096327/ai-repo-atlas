# maplexrain/unyra

⭐ 164 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/maplexrain/unyra) · 个人维护 · 中文 README

**本地优先的 AI 探索式学习桌面应用：把问题变成可积累的知识节点**

基于 Electron/React/TypeScript 的 Windows 桌面应用，将用户想理解的问题转化为目标，生成大纲拓扑图并拆分为知识节点，由四个角色 agent（导师、助理、测验、设计）协作撰写课程文档、出题、批改。文档支持 KaTeX、Mermaid、FunctionPlot、交互组件，另有课堂、视频、PDF/网页精读等材料形式。数据（用户、目标、文档、附件）全部存于本地 YAML/JSON 文件，模型请求仅发往用户配置的提供商，主进程代理并限制可访问地址。目前提供 Windows 10/11 x64 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四角色 agent 团队：分组聊天、任务分发、后台长任务持续运行
- 目标→大纲→节点→文档的学习结构，节点依赖构成可复用图谱
- 课程渲染支持公式、图表、函数绘图与 15 种文档组件
- 本地优先存储，节点/对话/配置为本地 YAML/JSON 文件，支持 .unr 打包导出

## 适用场景

- 把想弄懂的问题拆解成大纲树并系统学习
- 为阅读的代码库或报错生成一次性讲解文档
- 离线全屏考试、手写答题卡拍照批改与错题讲解
- 手机扫码将图片素材经局域网传入当前学习目标

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  **A local-first AI desktop app for exploratory learning**
> L119: - **Models**: DeepSeek is the default; built-in providers include DeepSeek, Kimi, Zhipu GLM, Alibaba Cloud Bailian

## 星数曲线

```mermaid
xychart-beta
    title "maplexrain/unyra 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 137 --> 166
    line [139, 140, 143, 145, 147, 148, 150, 156, 157, 158, 162, 163, 164, 164]
```

2026-11-22 139 → 2026-12-21 164（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `64f79841f244` · [字段定义](../../DATASET.md)*
