# carbonhq-labs/ade

⭐ 5 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/carbonhq-labs/ade) · [官网](https://carbonhq.sh) · 组织维护

**给开发者的 macOS 工作区：并排运行多个编码 AI Agent**

一个 macOS 原生工作区应用，用于在并排聊天界面中运行 Claude Code、Codex、Grok Build、pi、fx 等编码 Agent CLI。为每个会话提供独立 Git worktree，内置文件、diff、pull request、issue 浏览与浏览器预览；提供 Atoms（带记忆与例程的常驻任务）、Canvas 设计画布、Spaces 文档/幻灯/视频管理、GitHub/Linear issue 关联、定时自动化。桌面应用经 Tauri 构建，另附独立 CLI 与可作服务器的无头安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并排运行多个支持的编码 Agent CLI，会话各自使用独立 Git worktree
- Atoms：带独立聊天、记忆与例程的常驻任务实体
- Canvas 画布设计并可用 Ask 将反馈钉在图层或区域
- 定时自动化：按计划在项目 checkout 的新会话中运行 prompt

## 适用场景

- 同时运行多个编码 Agent 并在一个应用里审查 diff 与 PR
- 给 Agent 分配周期性任务（如每日准备 release notes 或链接检查）
- 在与 Agent 协作时用画布做设计并接收针对图层的反馈
- 在无头服务器上运行 Carbon server 管理会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Carbon is a macOS workspace for Claude Code, Codex, Grok Build, pi, and fx.
> L29: 2. Install and sign in to at least one [supported agent CLI][agents]. Carbon uses

## 星数曲线

```mermaid
xychart-beta
    title "carbonhq-labs/ade 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-14 4 → 2026-12-18 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `da3276067f05` · [字段定义](../../DATASET.md)*
