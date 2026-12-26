# the-snowpear/omp-studio

⭐ 363 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/the-snowpear/omp-studio) · [官网](https://the-snowpear.github.io/omp-studio/) · 个人维护 · 中文 README

**为 oh-my-pi 编程 Agent 提供多窗口桌面工作台**

OMP Studio 是 oh-my-pi（omp）AI 编程 Agent 的开源桌面外壳，支持 Windows、macOS 与 Linux。功能覆盖多窗口对话、子 Agent 管理（Agent Hub）、Git/Worktree 与 GitHub/GitLab 阅读、终端、聊天浏览器、电脑操作、SSH/WSL 2 工作区、MCP 与 Skills 管理、评测工作区、语音输入等。模型与登录沿用 OMP 的 models.yml / omp login，仓库不内置供应商密钥。提供安装包、独立 Web 工作台运行环境包与源码构建路径，源码构建需 Node.js 24 LTS、Git 和 Bun。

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

- 窗口可拖成浮窗、吸附分屏、停靠或独立系统窗口，重启后恢复布局
- Agent Hub 集中查看子 Agent 状态、请求数与 Token 用量
- Time Travel 按回合保存快照，可分别恢复代码或对话
- 独立 Web 工作台支持局域网 HTTPS、设备配对与接管

## 适用场景

- 并行运行多个编程 Agent 并统一审查代码改动
- 通过 SSH 或 WSL 2 在远程项目中运行 Agent
- 在浏览器或手机上接管本地工作台的会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  AI coding workbench for oh-my-pi (<code>omp</code>) AI coding agent
> L26: **OMP Studio** 是 oh-my-pi（`omp`）的开源 **AI 编程工作台**，支持 Windows、macOS 与 Linux。从准备任务、并行运行 Agent，到查看工具结果和审查代码改动，对话、Git、终端
> L265: OMP Studio 是 omp 的桌面外壳。模型、登录、Skills 和会话都沿用 OMP 自己的配置与格式；Studio 通过 Bridge 调用 Runtime 的语义能力，不包装终端。上游 OMP 的缺陷请提交到 can

## 星数曲线

```mermaid
xychart-beta
    title "the-snowpear/omp-studio 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 236 --> 374
    line [247, 251, 255, 258, 261, 269, 277, 285, 290, 291, 298, 316, 322, 323, 325, 324, 328, 332, 333, 335, 341, 345, 349, 353, 359, 362, 363]
```

2026-11-27 247 → 2026-12-26 363（+116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `36349fb2484a` · [字段定义](../../DATASET.md)*
