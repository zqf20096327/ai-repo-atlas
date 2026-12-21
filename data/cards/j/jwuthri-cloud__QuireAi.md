# jwuthri-cloud/QuireAi

⭐ 89 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/jwuthri-cloud/QuireAi) · [官网](https://jwuthri-cloud.github.io/QuireAi/) · 个人维护

**Jupyter 笔记本的 AI-native IDE：让 agent 读内核状态并编辑运行单元格**

本地运行的 Jupyter notebook 工作台，打开真实 Jupyter 内核上的普通 .ipynb 文件。通过本机 claude CLI（Claude Agent SDK）接入 Claude，也可选 Codex 或 opencode 作为 agent：读取单元格、输出与活动变量，编辑并运行单元格，可并行尝试多种方案，每处编辑可保留或撤销，并有 Read/Ask/Auto 三种权限模式。围绕 AI 的是完整工作台：步进调试器、变量浏览器、带 diff 的 Git、终端、富输出、补全与导出。无 API key，依赖本地 CLI 登录；内置终端仅限 macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Claude Agent SDK 调用本地 claude CLI，无需 API key
- Read/Ask/Auto 权限模式，Claude 的每处单元格编辑可逐一保留或撤销
- 暴露 read_cell/run_cell/inspect_variable 等 MCP 工具操作笔记本
- 上下文按节展示并计 token，@单元格/$变量 提及与图片附件

## 适用场景

- 让 agent 在真实 Jupyter 内核上探索数据并解释运行结果
- 用 Ask 模式让 Claude 提议单元格改动，逐条审阅后保留
- 同一笔记本内并排尝试多种实现方案
- 远程机器上经 SSH 端口转发在本地浏览器编辑 notebook

## 场景标签

`编码 Agent` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An AI-native IDE for Jupyter notebooks.** Quire opens plain `.ipynb` files on real Jupyter kernels,
> L100: Quire talks to Claude through the Claude Agent SDK,
> L100: Quire talks to Claude through the Claude Agent SDK,

## 星数曲线

```mermaid
xychart-beta
    title "jwuthri-cloud/QuireAi 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-21"]
    y-axis "stars" 88 --> 93
    line [91, 92, 91, 90, 89, 89]
```

2026-12-07 91 → 2026-12-21 89（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `a607b2f0aaab` · [字段定义](../../DATASET.md)*
