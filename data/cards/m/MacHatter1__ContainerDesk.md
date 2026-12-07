# MacHatter1/ContainerDesk

⭐ 43 · Swift · MIT · 推送 2026-12-03 · [GitHub](https://github.com/MacHatter1/ContainerDesk) · [官网](https://www.containerdesk.dev) · 个人维护

**给 macOS 开发者的 Apple/Docker 容器原生图形管理台**

SwiftUI 编写的 macOS 原生应用，围绕 Apple container CLI 1.5.0 与 Docker CLI 提供统一窗口：浏览/运行/构建容器与镜像、Volumes、网络、Compose、Kubernetes 与清理，配 CPU/内存实时仪表、内置终端、日志合并与 Stats 图表。附带 Local AI 模块：从 Hugging Face 发现或下载 MLX 模型，启动仅绑定 127.0.0.1 的 MLX-LM 推理服务并提供 Chat Playground，对话仅存内存。要求 macOS 26+、Apple silicon；MLX 功能需另行安装 Python 与 MLX-LM 0.32.2。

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

- Apple 容器与 Docker 容器在同一窗口统一管理，操作记录于 Activity
- 容器级 CPU/内存实时仪表（70%/90% 阈值变色）与 15/60 分钟 Stats 图表
- 内置终端、日志合并过滤导出、Stacks 分组与环境配置文件
- 本地 MLX 模型服务与 Chat Playground，仅绑定 127.0.0.1，对话不落盘

## 适用场景

- 用图形界面管理 Apple container 运行时的容器、镜像与网络
- 在同一窗口查看和操作已有 Docker 引擎中的容器
- 在 Mac 本地启动 MLX 模型并进行离线对话
- 扫描并按项清理未使用的容器、镜像与卷

## 场景标签

`聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L3: **A native macOS workspace for Apple containers and Docker containers.**
> L24: - **Local AI built in.** Discover MLX models, serve one on `127.0.0.1`, and chat with it. Conversations stay in mem
> L42:  Local AI : run an app-owned MLX-LM server on loopback and chat with it. Prompts and replies stay in memory and nev

## 星数曲线

```mermaid
xychart-beta
    title "MacHatter1/ContainerDesk 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-25", "2026-12-07"]
    y-axis "stars" 32 --> 44
    line [33, 38, 39, 40, 41, 42, 43, 43]
```

2026-11-02 33 → 2026-12-07 43（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `c43dd7f472d4` · [字段定义](../../DATASET.md)*
