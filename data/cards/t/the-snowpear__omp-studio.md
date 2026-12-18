# the-snowpear/omp-studio

⭐ 335 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/the-snowpear/omp-studio) · [官网](https://the-snowpear.github.io/omp-studio/) · 组织维护 · 中文 README

**oh-my-pi AI 编程 Agent 的跨平台桌面工作台**

面向 oh-my-pi（omp）AI 编程 Agent 的开源桌面 GUI，覆盖 Windows、macOS 与 Linux。对话、Git、终端、浏览器、电脑操作、SSH/WSL 工作区在同一界面编排，窗口可拖成浮窗、吸附分屏或独立系统窗口并持久化布局。提供 Agent Hub 查看子 Agent 状态与 Token 用量、按回合的 Time Travel 快照恢复、MCP/Skills/插件统一管理，以及独立 Web 工作台与手机局域网配对。模型与登录沿用 OMP 的 models.yml / omp login，仓库不内置供应商密钥。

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

- 窗口化工作台：浮窗、吸附、六种布局模板、重启恢复
- Agent Hub 集中查看子 Agent 状态、请求数与 Token 用量
- Time Travel 按回合快照，可分别恢复代码或对话
- 独立 Web 工作台：浏览器配对、局域网 HTTPS、设备接管

## 适用场景

- 在一台桌面机上并行管理多个 AI 编程任务与子 Agent
- 通过 SSH/WSL 2 操作远程项目中的 Agent 与 Git
- 在浏览器或手机上接管本地运行中的 Agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  AI coding workbench for oh-my-pi (<code>omp</code>) AI coding agent
> L26: **OMP Studio** 是 oh-my-pi（`omp`）的开源 **AI 编程工作台**，支持 Windows、macOS 与 Linux。从准备任务、并行运行 Agent，到查看工具结果和审查代码改动，对话、Git、终端

## 星数曲线

```mermaid
xychart-beta
    title "the-snowpear/omp-studio 星数(近 22 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 210 --> 344
    line [221, 229, 238, 247, 251, 255, 258, 261, 269, 277, 285, 290, 291, 298, 316, 322, 323, 325, 324, 328, 332, 333]
```

2026-11-23 221 → 2026-12-18 333（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `97798569ac06` · [字段定义](../../DATASET.md)*
