# ZackO2o/XyzCode

⭐ 75 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ZackO2o/XyzCode) · [官网](https://github.com/ZackO2o/dsh-focusdeck#readme) · 个人维护 · 中文 README

**9.5 MB 纯 Rust 原生 AI 编码工作台，带后台代理与审批驾驶舱**

以纯 Rust（egui GPU 界面 + tokio + 内嵌 SQLite WAL/FTS5）实现的桌面 AI 工作台，无 Electron/Node/Python 运行时依赖，单二进制 9.58 MB。核心机制：后台 Steward 代理在隔离 Git Worktree 中工作，经 L2 审批驾驶舱以决策卡片呈现内联 Diff，支持 J/K/D/Y/R 键盘审批与 15 秒撤销合并；提供 6 级思考强度、工作区/全权限/只读三种执行权限、27 种职业模板与桌面数字蛋雷达。提供预编译包与源码构建。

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

- 后台代理在隔离 Git Worktree 中运行，经 L2 卡片审批并支持 15 秒撤销合并
- 6 级思考强度与三种执行权限范围在对话框栏一键切换
- 混合检索长期记忆（语义 + FTS5 BM25 + 实体图 + 时间衰减）
- 27 种职业模板，含 AI 视频制作工作台与 .srt/.csv 导出

## 适用场景

- 用后台代理并行处理编码任务，通过审批卡片控制合并
- 以轻量原生应用替代 Electron 类 AI 编程工具的使用场景
- 在本地管理模型密钥、MCP 插件与加密密钥库

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L36: **XyzCode** is built from scratch in **100% Pure Rust (`egui` GPU + `tokio` + embedded SQLite WAL/FTS5 + pure-Rust 
> L39: - **Focus Approval Cockpit (L2)**: Background Steward agents work silently inside isolated Git Worktrees and surfac
> L112:  - Auto-detects local environment API keys (`DEEPSEEK_API_KEY`, `OPENAI_API_KEY`, `MINIMAX_API_KEY`, `GEMINI_API_K

## 星数曲线

```mermaid
xychart-beta
    title "ZackO2o/XyzCode 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 58 --> 76
    line [59, 75, 75]
```

2026-12-31 59 → 2027-01-02 75（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `52c51dea58f2` · [字段定义](../../DATASET.md)*
