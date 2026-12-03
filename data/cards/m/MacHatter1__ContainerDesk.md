# MacHatter1/ContainerDesk

⭐ 43 · Swift · MIT · 推送 2026-11-29 · [GitHub](https://github.com/MacHatter1/ContainerDesk) · [官网](https://www.containerdesk.dev) · 个人维护

**macOS 原生容器管理工作台，附本地 MLX 聊天**

面向 Apple container 与 Docker 运行时的 macOS 原生 SwiftUI 应用：以可搜索表格统一管理容器、镜像、卷、网络、注册表、构建、Compose、Kubernetes 与清理；提供实时 CPU/内存仪表、内置终端、日志合并过滤、Stats 图表、栈分组与环境配置文件。本地 AI 部分：发现/下载 MLX 模型，在 127.0.0.1 启动 MLX-LM 推理服务，并通过 Chat Playground 对话，对话仅存内存。通过源码脚本构建，要求 macOS 26+ 与 Apple silicon。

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

- 统一窗口管理 Apple 与 Docker 容器、镜像、卷、网络、Compose 与 Kubernetes
- 容器实时 CPU/内存仪表（70% 变黄、90% 变红）与 15/60 分钟 Stats 图表
- 内置终端、合并日志流、栈分组与可导入导出的环境配置文件
- 本地 MLX-LM 推理服务绑定 127.0.0.1，提供 OpenAI 兼容 /v1 端点与聊天界面

## 适用场景

- 在 macOS 图形界面统一管理 Apple 与 Docker 容器
- 查看容器资源占用、日志并执行清理
- 在本机运行 MLX 模型并进行本地聊天

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: Browse, run, build, inspect and clean up Apple containers with live resource gauges and a built-in terminal. Manage 
> L24: - **Local AI built in.** Discover MLX models, serve one on `127.0.0.1`, and chat with it. Conversations stay in mem
> L90: ### Local AI

## 星数曲线

```mermaid
xychart-beta
    title "MacHatter1/ContainerDesk 星数(近 10 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-25", "2026-12-03"]
    y-axis "stars" 2 --> 46
    line [5, 31, 33, 38, 39, 40, 41, 42, 43, 43]
```

2026-10-31 5 → 2026-12-03 43（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `ce6d0372a6fd` · [字段定义](../../DATASET.md)*
