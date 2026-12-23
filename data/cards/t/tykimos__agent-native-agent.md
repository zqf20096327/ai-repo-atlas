# tykimos/agent-native-agent

⭐ 159 · HTML · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/tykimos/agent-native-agent) · [官网](https://github.com/tykimos/ana-starter) · 个人维护

**以编码 Agent 为运行时的自托管应用：边看面板边对话驱动应用演进**

ANA 是一个自托管应用框架：用户通过浏览器仪表盘与运行在 tmux 中的编码 Agent（如 Claude Code）对话，Agent 读取数据、提出修改提案，经批准后直接改写应用自身代码并热更新，无需 PR 与发布步骤。基础版含 PRD、Work、Knowledge、Requests、Evolve、Update 六个标签页，运行时零依赖，通过 GitHub Codespaces 可免本地安装。限制：需 Node ≥ 24、tmux 与编码 Agent CLI；商业 Pro 版提供知识图谱、多工作区与离线版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 即运行时：批准后直接改写应用代码并热重载
- tmux capture-pane 回显 + SSE 追加式账本的零依赖通信机制
- 提供 install skill 脚本一键检测、安装并健康检查
- 支持手绘草图作为输入，Agent 依此构建界面

## 适用场景

- 个人或小团队用对话方式从零搭出自己的工作应用
- 在使用过程中持续让 Agent 改进应用行为
- 用 GitHub Codespaces 在浏览器中免本地安装体验

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L22: **ANA is an _Agent‑Native Agent_ for _Agent‑Native Lifestyle_ (ANL).** It is a self‑hosted app you operate by **wat
> L57: There is **no bridge and no MCP**. The browser posts to the server, the server injects the text straight into the t

## 星数曲线

```mermaid
xychart-beta
    title "tykimos/agent-native-agent 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-23"]
    y-axis "stars" 149 --> 160
    line [150, 151, 157, 158, 157, 158, 159, 159]
```

2026-11-24 150 → 2026-12-23 159（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `72f20f11df13` · [字段定义](../../DATASET.md)*
