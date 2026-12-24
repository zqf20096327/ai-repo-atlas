# the-snowpear/omp-studio

⭐ 362 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/the-snowpear/omp-studio) · [官网](https://the-snowpear.github.io/omp-studio/) · 个人维护 · 中文 README

**oh-my-pi 编程 Agent 的桌面工作台：多窗口对话与代码审查**

面向 oh-my-pi（omp）AI 编程 Agent 的开源桌面 GUI 与可编排工作台，支持 Windows、macOS 与 Linux。核心机制是把对话、Git、终端、浏览器等工具做成可拖拽吸附、停靠与浮窗化的窗口，并提供 Agent Hub 管理子 Agent、按回合保存快照的 Time Travel 恢复、统一模型配置与 Skills/Plugins/MCP 管理中心。模型与登录沿用 OMP 的 models.yml / omp login，仓库不内置供应商密钥；桌面端提供安装包，也可从源码运行或以独立 Web 工作台在浏览器中使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可拖拽编排的窗口化工作台：浮窗、分屏吸附、布局模板、重启后恢复
- Agent Hub 集中查看主对话与子 Agent 的状态、Token 用量与花费
- Time Travel 按回合快照，可分别恢复代码或对话
- 独立 Web 工作台：局域网 HTTPS、设备配对与接管

## 适用场景

- 并行运行多个编程 Agent 并集中跟进任务与审批
- 在同一工作台内审查 Agent 的文件改动并完成 Git 操作
- 通过 SSH/WSL 2 在远程项目上运行 Agent
- 局域网内用手机或平板接管桌面上的会话

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L1: OMP Studio — Desktop GUI &amp; Arrangeable Workbench for oh-my-pi (omp) AI Coding Agent｜把 Agent 装进一张随你摆放的工作台
> L26: **OMP Studio** 是 oh-my-pi（`omp`）的开源 **AI 编程工作台**，支持 Windows、macOS 与 Linux。从准备任务、并行运行 Agent，到查看工具结果和审查代码改动，对话、Git、终端
> L265: OMP Studio 是 omp 的桌面外壳。模型、登录、Skills 和会话都沿用 OMP 自己的配置与格式；Studio 通过 Bridge 调用 Runtime 的语义能力，不包装终端。上游 OMP 的缺陷请提交到 can

## 星数曲线

```mermaid
xychart-beta
    title "the-snowpear/omp-studio 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 216 --> 372
    line [229, 238, 247, 251, 255, 258, 261, 269, 277, 285, 290, 291, 298, 316, 322, 323, 325, 324, 328, 332, 333, 335, 341, 345, 349, 353, 359]
```

2026-11-25 229 → 2026-12-24 359（+130）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5bacc8088917` · [字段定义](../../DATASET.md)*
