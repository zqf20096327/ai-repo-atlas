# the-snowpear/omp-studio

⭐ 335 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/the-snowpear/omp-studio) · [官网](https://the-snowpear.github.io/omp-studio/) · 个人维护 · 中文 README

**oh-my-pi 编程 Agent 的桌面工作台：多窗口对话与 Git 终端浏览器集成**

OMP Studio 是 oh-my-pi（omp）AI 编程 Agent 的开源桌面外壳，支持 Windows、macOS 与 Linux。功能覆盖多场并行对话、子 Agent 管理（Agent Hub）、Git/Worktree 操作、SSH/WSL 2 远程工作区、聊天浏览器、电脑操作、MCP/Skills 管理与评测工作区；窗口可拖拽吸附、停靠或成为独立系统窗口。模型与登录沿用 OMP 的 models.yml / omp login，仓库不内置供应商密钥。提供安装包、独立 Web 工作台与源码运行（需 Node.js 22+、Git 和 Bun）。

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

- 可拖拽吸附/停靠/浮窗的窗口化工作台，重启后恢复布局
- Agent Hub 集中查看子 Agent 状态、请求数与 Token 用量
- 聊天浏览器、电脑操作、SSH/WSL 2 工作区与 MCP 动态挂载
- 独立 Web 工作台：局域网 HTTPS、设备配对与接管

## 适用场景

- 在同一工作台中并行运行多个编程 Agent 并审查代码改动
- 通过 SSH 或 WSL 2 在远程项目上运行 Agent、编辑文件
- 局域网内从手机或平板配对接管本地项目会话
- 集中管理 MCP、Skills、供应商账户与模型角色配置

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L26: **OMP Studio** 是 oh-my-pi（`omp`）的开源 **AI 编程工作台**，支持 Windows、macOS 与 Linux。从准备任务、并行运行 Agent，到查看工具结果和审查代码改动，对话、Git、终端
> L265: OMP Studio 是 omp 的桌面外壳。模型、登录、Skills 和会话都沿用 OMP 自己的配置与格式；Studio 通过 Bridge 调用 Runtime 的语义能力，不包装终端。上游 OMP 的缺陷请提交到 can

## 星数曲线

```mermaid
xychart-beta
    title "the-snowpear/omp-studio 星数(近 23 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 210 --> 346
    line [221, 229, 238, 247, 251, 255, 258, 261, 269, 277, 285, 290, 291, 298, 316, 322, 323, 325, 324, 328, 332, 333, 335]
```

2026-11-23 221 → 2026-12-19 335（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6aeaef17186d` · [字段定义](../../DATASET.md)*
