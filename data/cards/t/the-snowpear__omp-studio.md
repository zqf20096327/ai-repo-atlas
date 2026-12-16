# the-snowpear/omp-studio

⭐ 332 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/the-snowpear/omp-studio) · [官网](https://the-snowpear.github.io/omp-studio/) · 个人维护 · 中文 README

**oh-my-pi AI 编程 Agent 的桌面工作台 GUI**

OMP Studio 是 oh-my-pi（omp）AI 编程 Agent 的开源桌面外壳，支持 Windows、macOS 与 Linux。提供可拖拽、吸附、停靠的多窗口工作台，覆盖多对话并行、子 Agent 管理、Git/Worktree 审查、终端、聊天浏览器、电脑操作、SSH/WSL 2 远程项目，以及 MCP、Skills、Plugins 的集中管理。模型与登录沿用 OMP 的 models.yml / omp login，本仓库不内置供应商密钥。另提供独立 Web 工作台，可在浏览器或手机上接管本地会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对话与工具可拖成浮窗、吸附分屏、停靠或独立系统窗口，重启后恢复布局
- Agent Hub 集中查看子 Agent 状态、请求、Token 用量与花费
- 按回合保存工作区快照的 Time Travel，可分别恢复代码或对话（默认关闭）
- 独立 Web 工作台支持浏览器配对、局域网 HTTPS 与设备授权管理

## 适用场景

- 在同一工作台并行运行多个编程 Agent 并审查代码改动
- 通过 SSH/WSL 2 在远程机器项目上运行 Agent
- 在浏览器或手机上继续本机已有的 Agent 会话
- 集中管理 MCP、Skills、Plugins 与模型供应商账户

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  AI coding workbench for oh-my-pi (<code>omp</code>) AI coding agent
> L265: OMP Studio 是 omp 的桌面外壳。模型、登录、Skills 和会话都沿用 OMP 自己的配置与格式；Studio 通过 Bridge 调用 Runtime 的语义能力，不包装终端。上游 OMP 的缺陷请提交到 can

## 星数曲线

```mermaid
xychart-beta
    title "the-snowpear/omp-studio 星数(近 20 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 211 --> 338
    line [221, 229, 238, 247, 251, 255, 258, 261, 269, 277, 285, 290, 291, 298, 316, 322, 323, 325, 324, 328]
```

2026-11-23 221 → 2026-12-16 328（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `1a825ee32bbf` · [字段定义](../../DATASET.md)*
