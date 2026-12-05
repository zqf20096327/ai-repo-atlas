# Llama-Recipe-Manager/llama-recipe-manager

⭐ 10 · Svelte · MIT · 推送 2026-11-23 · [GitHub](https://github.com/Llama-Recipe-Manager/llama-recipe-manager) · [官网](https://llama-recipe-manager.github.io) · 个人维护

**管理 llama-server 启动参数的本地桌面启动器**

Tauri 2 + Svelte 5 + Rust 构建的原生桌面应用，将 llama.cpp 的 llama-server 调用保存为命名 recipe，一键切换模型与 GPU 布局，避免手动调整大量命令行旗标。本地优先：无账号、无遥测、无网络依赖，recipe 存于 SQLite；内置旗标拒绝列表、路径限制与输入校验等安全机制；跨 macOS、Linux、Windows 平台并提供原生主题。提供 Releases 预构建包，也可用 bun 从源码构建。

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

- 将 llama-server 调用保存为命名 recipe，一键切换
- 本地优先：无账号、无遥测，recipe 存储在 SQLite
- 旗标拒绝列表、路径限制、输入校验等安全机制
- macOS/Linux/Windows 跨平台原生应用

## 适用场景

- 同时管理多个本地模型的启动参数配置
- 频繁切换 llama-server 模型与 GPU 布局时避免手敲旗标
- 离线环境下管理本地 LLM 服务启动

## 场景标签

 · 领域:LLM 基础设施/本地推理工具

## 证据(README 行号)

> L5: **A native desktop launcher for `llama-server`.**
> L7: Save your `llama.cpp` invocations as named _recipes_, switch between them in one click, stop juggling flags.

## 星数曲线

```mermaid
xychart-beta
    title "Llama-Recipe-Manager/llama-recipe-manager 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-05"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-11-30 10 → 2026-12-05 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `50ae76066662` · [字段定义](../../DATASET.md)*
