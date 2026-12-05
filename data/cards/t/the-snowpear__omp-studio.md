# the-snowpear/omp-studio

⭐ 285 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/the-snowpear/omp-studio) · [官网](https://the-snowpear.github.io/omp-studio/) · 组织维护 · 中文 README

**oh-my-pi 编码 Agent 的跨平台桌面 GUI 与可编排工作台**

基于 Electron 与 React 的桌面应用，为 oh-my-pi（omp）AI 编码 Agent 提供图形化外壳：多会话并行对话、子 Agent 状态面板、Git/Worktree、终端、托管浏览器、电脑操作、MCP/Skills 管理与 SSH/WSL 工作区集成在同一窗口。窗口可拖动、吸附、分屏、钉为独立系统窗口，布局重启后恢复。通过类型化 Studio Bridge 直连 Runtime，不解析 TUI 文本；模型与登录沿用 OMP 的 models.yml / omp login，仓库不内置供应商密钥。另提供独立 Web 工作台用于局域网访问。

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

- 对话与工具窗口可浮动、吸附分屏、钉成独立系统窗口，布局重启恢复
- 通过类型化 Studio Bridge 对接 Runtime，Renderer 不接触 token 或进程句柄
- Time Travel 按回合保存工作区快照，可分别恢复代码或对话
- 统一模型配置页管理 Anthropic、OpenAI、OpenRouter、本地 LM Studio 等供应商

## 适用场景

- 在同一窗口并行管理多场编码 Agent 对话与审批
- 给子 Agent 的派生关系、Token 用量与花费做集中监控
- 通过 SSH/WSL 工作区在远程主机上运行 Agent 与 Git 操作
- 在局域网用手机或浏览器接管本机已有会话

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: **OMP Studio** 是 oh-my-pi（`omp`）AI Coding Agent 的跨平台桌面 GUI 与可视化工作台（支持 Windows、macOS 与 Linux）。它基于 Electron 与 React，将
> L326: OMP Studio 是 omp 的桌面外壳。模型、登录、Skills 和会话都沿用 OMP 自己的配置与格式；Studio 通过 Bridge 调用 Runtime 的语义能力，不包装终端。上游 OMP 的缺陷请提交到 can

## 星数曲线

```mermaid
xychart-beta
    title "the-snowpear/omp-studio 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 215 --> 291
    line [221, 229, 238, 247, 251, 255, 258, 261, 269, 277, 285]
```

2026-11-23 221 → 2026-12-05 285（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `af2526fc9f66` · [字段定义](../../DATASET.md)*
