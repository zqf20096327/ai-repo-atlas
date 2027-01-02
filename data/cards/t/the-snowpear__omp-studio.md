# the-snowpear/omp-studio

⭐ 378 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/the-snowpear/omp-studio) · [官网](https://the-snowpear.github.io/omp-studio/) · 个人维护 · 中文 README

**oh-my-pi AI 编程 Agent 的跨平台桌面工作台**

为 oh-my-pi（omp）AI 编程 Agent 提供的开源桌面外壳，支持 Windows、macOS 与 Linux，覆盖从任务准备、并行运行 Agent 到审查代码改动的流程。关键机制：多窗口可停靠/浮窗布局、子 Agent 集中管理（Agent Hub）、内置 Git/终端/浏览器/SSH/WSL 2 工作区、Time Travel 回合快照恢复、能力中心动态挂载 MCP 与 Skills。模型密钥不内置，走 OMP 的 models.yml 与 omp login；另有独立 Web 工作台支持局域网设备配对访问。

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

- 对话与工具可拖成浮窗、吸附分屏或独立系统窗口，重启恢复布局
- Agent Hub 集中查看主对话与子 Agent 的状态、请求数与 Token 用量
- 内置 Git/Worktree、SSH 与 WSL 2 工作区，可在远端运行 Agent
- Web 工作台支持局域网 HTTPS 配对手机或平板接管会话

## 适用场景

- 并行运行多个编码 Agent 并统一查看状态与用量
- 在 SSH/WSL 2 远程项目中运行 Agent、编辑文件与 Git 操作
- 按回合回滚或部分恢复代码与对话（Time Travel）
- 在局域网内用手机或平板继续本地项目的会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: **OMP Studio** 是 oh-my-pi（`omp`）的开源 **AI 编程工作台**，支持 Windows、macOS 与 Linux。从准备任务、并行运行 Agent，到查看工具结果和审查代码改动，对话、Git、终端
> L265: OMP Studio 是 omp 的桌面外壳。模型、登录、Skills 和会话都沿用 OMP 自己的配置与格式；Studio 通过 Bridge 调用 Runtime 的语义能力，不包装终端。上游 OMP 的缺陷请提交到 can

## 星数曲线

```mermaid
xychart-beta
    title "the-snowpear/omp-studio 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 267 --> 388
    line [277, 285, 290, 291, 298, 316, 322, 323, 325, 324, 328, 332, 333, 335, 341, 345, 349, 353, 359, 362, 363, 366, 368, 372, 375, 378, 378]
```

2026-12-04 277 → 2027-01-02 378（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `964862608081` · [字段定义](../../DATASET.md)*
