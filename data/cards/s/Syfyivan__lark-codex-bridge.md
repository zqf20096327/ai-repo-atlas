# Syfyivan/lark-codex-bridge

⭐ 25 · JavaScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Syfyivan/lark-codex-bridge) · 个人维护 · 中文 README

**把飞书/Lark 消息接入本地 AI 编码 Agent 的零依赖桥接器**

以 pnpm monorepo 组织的桥接器：bridge 包以 headless 方式连接飞书/Lark 与本地 AI 编码 Agent（Codex / Claude Code / Coco / Agent Gateway / 通用 API），双方通过共享的 pet-event 契约包通信，桥接器与桌面宠物作为独立进程经 loopback HTTP/SSE 交互。仓库聚焦 headless 桥接与线缆契约，Live2D 桌面宠物已迁移至独立仓库。开发用 pnpm install/check/test 运行各工作区。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖的飞书/Lark ↔ 本地 Agent 桥接，可发布到 npm
- 共享 pet-event 契约包统一两侧事件词汇
- 与桌面宠物独立进程，经 127.0.0.1 HTTP/SSE 通信
- 支持 Codex / Claude Code / Coco / Agent Gateway / 通用 API 多种后端

## 适用场景

- 在飞书/Lark 中向本地 AI 编码 Agent 下发任务
- 统一管理桥接器与宠物端的事件协议
- 以 headless 方式部署 Agent 桥接服务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A zero-dependency Feishu/Lark ↔ local AI coding agent bridge (`Codex` / `Claude Code` / `Coco` / `Agent Gateway` / g
> L15: The bridge and the pet stay **independent processes**, linked over loopback HTTP/SSE:

## 星数曲线

```mermaid
xychart-beta
    title "Syfyivan/lark-codex-bridge 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 24 --> 27
    line [26, 25, 25]
```

2026-12-14 26 → 2026-12-18 25（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `72ff446bc30b` · [字段定义](../../DATASET.md)*
