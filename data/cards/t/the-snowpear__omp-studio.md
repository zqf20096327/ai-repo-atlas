# the-snowpear/omp-studio

⭐ 325 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/the-snowpear/omp-studio) · [官网](https://the-snowpear.github.io/omp-studio/) · 组织维护 · 中文 README

**oh-my-pi 编程 Agent 的桌面工作台：多窗口对话、Git、终端与浏览器**

面向 oh-my-pi（omp）AI 编程 Agent 的开源桌面外壳，支持 Windows/macOS/Linux。通过 Bridge 调用 omp Runtime 的语义能力，提供可拖拽吸附的多窗口工作台：多会话并排、子 Agent 状态中心、Git/Worktree 审查、终端、聊天浏览器、电脑操作、SSH/WSL 2 工作区、MCP/Skills 管理、会话快照恢复与 Web 工作台。模型与登录沿用 OMP 的 models.yml / omp login，仓库不内置供应商密钥；macOS 预览版为 ad hoc 签名，首次打开需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可拖拽、吸附、停靠的多窗口工作台，重启后恢复布局
- Agent Hub 集中查看子 Agent 状态、请求数、Token 用量与花费
- Time Travel 按回合保存工作区快照，可分别恢复代码或对话
- 独立 Web 工作台支持局域网 HTTPS、设备配对与接管

## 适用场景

- 并行运行多个编程 Agent 并按任务摆放工作空间
- 在同一界面内审查 Agent 的文件改动并完成 Git 提交
- 通过 SSH 或 WSL 2 在远程/子系统项目中运行 Agent
- 手机或局域网设备配对后继续本地会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: OMP Studio — Desktop GUI &amp; Arrangeable Workbench for oh-my-pi (omp) AI Coding Agent｜把 Agent 装进一张随你摆放的工作台
> L26: **OMP Studio** 是 oh-my-pi（`omp`）的开源 **AI 编程工作台**，支持 Windows、macOS 与 Linux。从准备任务、并行运行 Agent，到查看工具结果和审查代码改动，对话、Git、终端
> L265: OMP Studio 是 omp 的桌面外壳。模型、登录、Skills 和会话都沿用 OMP 自己的配置与格式；Studio 通过 Bridge 调用 Runtime 的语义能力，不包装终端。上游 OMP 的缺陷请提交到 can

## 星数曲线

```mermaid
xychart-beta
    title "the-snowpear/omp-studio 星数(近 18 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 211 --> 335
    line [221, 229, 238, 247, 251, 255, 258, 261, 269, 277, 285, 290, 291, 298, 316, 322, 323, 325]
```

2026-11-23 221 → 2026-12-14 325（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d40c3fcc41b2` · [字段定义](../../DATASET.md)*
