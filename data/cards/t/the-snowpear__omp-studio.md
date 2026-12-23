# the-snowpear/omp-studio

⭐ 353 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/the-snowpear/omp-studio) · [官网](https://the-snowpear.github.io/omp-studio/) · 个人维护 · 中文 README

**oh-my-pi AI 编程 Agent 的跨平台桌面工作台 GUI**

oh-my-pi（omp）编程 Agent 的开源桌面外壳，支持 Windows/macOS/Linux。提供可拖拽停靠的多窗口工作台：多场对话并排、子 Agent 集中管理（Agent Hub）、Git/Worktree、终端、聊天浏览器、电脑操作、SSH/WSL 2 远程工作区、MCP 动态挂载、语音听写与评测工作区。模型与登录沿用 OMP 的 models.yml/omp login，仓库不内置供应商密钥。另有可独立启动的 Web 工作台，支持局域网 HTTPS 与设备配对。提供安装包与源码运行两条路径。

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

- 可拖拽为浮窗、分屏、独立系统窗口的工作台布局，重启后恢复
- Agent Hub 集中查看主对话与子 Agent 状态、Token 用量与花费
- 按回合保存工作区快照的 Time Travel 恢复功能
- 独立 Web 工作台支持局域网 HTTPS、设备配对与撤销授权

## 适用场景

- 在桌面端并行运行多个编程 Agent 并审查代码改动
- 通过 SSH/WSL 2 在远程项目上运行 Agent、编辑文件和使用 Git
- 用手机或浏览器在局域网内接管本地会话
- 集中管理 MCP、Skills、插件与模型供应商账户

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L1: OMP Studio — Desktop GUI &amp; Arrangeable Workbench for oh-my-pi (omp) AI Coding Agent｜把 Agent 装进一张随你摆放的工作台
> L26: **OMP Studio** 是 oh-my-pi（`omp`）的开源 **AI 编程工作台**，支持 Windows、macOS 与 Linux。从准备任务、并行运行 Agent，到查看工具结果和审查代码改动，对话、Git、终端
> L265: OMP Studio 是 omp 的桌面外壳。模型、登录、Skills 和会话都沿用 OMP 自己的配置与格式；Studio 通过 Bridge 调用 Runtime 的语义能力，不包装终端。上游 OMP 的缺陷请提交到 can

## 星数曲线

```mermaid
xychart-beta
    title "the-snowpear/omp-studio 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 208 --> 366
    line [221, 229, 238, 247, 251, 255, 258, 261, 269, 277, 285, 290, 291, 298, 316, 322, 323, 325, 324, 328, 332, 333, 335, 341, 345, 349, 353]
```

2026-11-24 221 → 2026-12-23 353（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `34e716f0902f` · [字段定义](../../DATASET.md)*
