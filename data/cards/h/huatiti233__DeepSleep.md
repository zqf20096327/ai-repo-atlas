# huatiti233/DeepSleep

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/huatiti233/DeepSleep) · 个人维护 · 中文 README

**给开发者的 Windows 本地 AI Agent 工作台，托管长耗时任务**

面向一线开发者与个人创作者的轻量级 Windows 本地 AI Agent 工作台，同时作为无 LangChain/AutoGen 绑定的从零搭建 Agent 的参考实现：核心后端仅依赖 Python 标准库，前端为原生 HTML/CSS/JS，桌面壳复用系统 WebView2。功能涵盖 SQLite WAL 无人值守任务队列、Git Worktree 隔离执行与基线测试防造假、SSH 原地原子补丁、Rust+FTS5 本地代码图谱、MCP 客户端与 SKILL.md 技能系统、三通道记忆隔离与请求级凭据防护。官方发行版政策禁用 Anthropic/Claude 模型服务，不捆绑外部 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite WAL 队列的无人值守长任务托管与晨报复盘
- Git Worktree 隔离执行，支持 Python/Node/Go/Cargo/.NET 测试识别与基线防'假绿'
- Rust + SQLite FTS5 本地代码图谱，毫秒级符号检索
- 原生 MCP 客户端与 SKILL.md 技能系统，兼容 AGENTS.md/CLAUDE.md 指令规范

## 适用场景

- 把大项目改代码、跑测试、通宵排错交给 Agent 无人值守完成
- 通过 SSH 在远端 Linux 服务器上原地打补丁并自动备份
- 检索大型代码库的符号、定义与引用
- 接入自选 MCP 服务扩展 Agent 工作流

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **从零手搓的轻量级本地 AI Agent 工作台与开源参考框架**
> L34: |**一线开发者 / 个人创作者**|一个**轻量级 Windows 本地 AI Agent 工作台**：无需捆绑独立 Electron / Chromium 浏览器（Windows 桌面壳复用系统 WebView2 Runtim
> L35: |**想从零自建 Agent 的工程师**|一套**无 LangChain / AutoGen / 前端构建链绑定的完整工程参考实现**：核心后端编排仅依赖 Python 标准库，前端为原生 HTML/CSS/JS，桌面外壳为轻量

## 星数曲线

```mermaid
xychart-beta
    title "huatiti233/DeepSleep 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2027-01-01 7 → 2027-01-02 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `35a18c0d700b` · [字段定义](../../DATASET.md)*
