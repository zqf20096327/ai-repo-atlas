# gitmuhammedalbayrak/distRA

⭐ 4 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/gitmuhammedalbayrak/distRA) · [官网](https://gitmuhammedalbayrak.github.io/distRA/) · 个人维护

**面向 IT 治理与 AI agent 的空间化 Linux 发行版/文件系统**

distRA 以 Debian 为基础提供 Kiosk 模式发行版与 3D/WebXR 空间桌面，用非自包含的类型化空间本体（Country→Land→…→Room→Desk→Document）替代嵌套目录，底层存储为扁平 blob 加 SQLite WAL。提供交互式 shell、JSON CLI、Python 单元测试、Podman 构建的 QEMU 启动镜像与 Web GUI。AI 侧支持从 Personnel & AI 面板创建绑定本地 Ollama 模型或 MCP 客户端的 AI 成员，并通过 stdio MCP server 暴露 11 个工具供 agent 操作空间结构。完整规范在 docs/ARCHITECTURE.md（土耳其语）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 严格非自包含的空间本体：任何对象不能包含自身，磁盘零嵌套目录
- 通过 MCP server 暴露 11 个工具供外部 AI agent 读写空间结构
- AI 成员可绑定本地 Ollama 模型（qwen2.5:1.5b / qwen2.5:7b）并被赋予空间权限
- Podman 构建 Debian Bookworm 内核+initramfs，QEMU 启动即进空间 shell

## 适用场景

- 用空间化的组织模型管理团队工作区与权限
- 让 MCP 兼容 agent（Claude、Cursor 等）在房间内协作并留下文档
- 从 Live 镜像启动不触碰宿主系统的空间桌面环境

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L18: **distRA** builds a **spatial digital twin of organizations and IT governance**, replacing nested directories with 
> L22: - **Persistent AI Personnel & Governance UI** — create AI staff members from the **Personnel & AI** tab, bind them 
> L64: Connect any MCP-compatible AI agent (Antigravity, Claude, Cursor, Codex) directly to `distRA` via `stdio`:

## 星数曲线

```mermaid
xychart-beta
    title "gitmuhammedalbayrak/distRA 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-22", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-13 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `4b42ebf2b097` · [字段定义](../../DATASET.md)*
