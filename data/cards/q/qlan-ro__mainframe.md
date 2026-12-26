# qlan-ro/mainframe

⭐ 45 · HTML · MIT · 推送 2026-12-25 · [GitHub](https://github.com/qlan-ro/mainframe) · [官网](https://github.com/qlan-ro/mainframe) · 个人维护

**统一管理多个 AI 编码 agent 的桌面开发环境**

将 Claude Code、Codex 等 AI 编码 CLI 收拢到一个界面：由一个 headless daemon 负责启动并监督各 agent CLI、管理项目与会话历史，并通过 HTTP/WebSocket API 暴露给客户端；桌面应用内置 daemon，也可在服务器上独立安装，支持远程配对与隧道访问。附带的辅助功能包括应用内文件编辑、沙箱预览、看板任务管理与移动端伴侣应用。项目由个人业余维护，处于开发中，Windows/Linux 版本未经测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- daemon + 客户端架构，全部功能经 HTTP/WebSocket API 暴露
- 统一接口切换 Claude、Codex 等 agent CLI 而不改工作流
- 多项目会话管理与跨项目历史
- 独立 daemon 可装在服务器，桌面/移动端远程配对

## 适用场景

- 在单一界面同时跟进多个项目的编码 agent 会话
- 在服务器上运行 agent，通过隧道从桌面或手机远程驱动
- 基于 daemon API 构建自己的 agent 管理界面或自动化

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: Mainframe brings all your AI coding agents into one interface. Instead of juggling terminal windows, switching betw
> L40: - **The daemon** — a headless service that does the real work: spawns and supervises the agent CLIs, owns projects 
> L61: - **Unified provider interface** — One app for Claude, Codex, and potentially other AI coding agents — switch provi

## 星数曲线

```mermaid
xychart-beta
    title "qlan-ro/mainframe 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-23", "2026-12-26"]
    y-axis "stars" 43 --> 46
    line [44, 45, 45]
```

2026-11-27 44 → 2026-12-26 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `81fc64046333` · [字段定义](../../DATASET.md)*
