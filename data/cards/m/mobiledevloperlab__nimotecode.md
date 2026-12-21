# mobiledevloperlab/nimotecode

⭐ 22 · JavaScript · 推送 2026-12-15 · [GitHub](https://github.com/mobiledevloperlab/nimotecode) · [官网](https://nimotecode.com/) · 组织维护

**面向开发者的 Android/iOS 移动 IDE：SSH、编辑器、终端、Git 与 AI Agent**

NimoteCode 是运行在 Android、iPhone 和 iPad 上的移动 IDE，支持本地与 SSH 项目：提供文件浏览编辑、终端、Git 状态与 diff 查看，并提供四种工作区模式（IDE、AI、Terminal、Host）。AI 部分为可选能力：AI Chat、内置 Agent、MCP 工具与外部 ACP Agent，用户接入自己的模型账户；也可通过 SSH 运行主机上已安装的 Agent CLI。Host 服务支持断开后恢复托管会话。安装来自 Google Play 与 App Store；Host 会话、部分高级功能需 Pro。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种模式：IDE、AI 协作、终端、Host 远程恢复
- Android 本地 Linux（PRoot Ubuntu，免 root）
- 内置 Agent 支持 MCP 工具与工具调用审批
- 接入自有模型 provider，外部 ACP Agent 兼容

## 适用场景

- 在手机/平板上继续开发电脑上的 SSH 项目
- 委托 Agent 修改文件并运行项目检查
- Android 设备免 root 进行本地 Linux 开发
- 断开后回到主机上仍在运行的 Agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: NimoteCode is a **mobile IDE for local and SSH projects**. Browse source files, make an edit, run project commands 
> L44: |**Work with AI in context**|AI Chat, the built-in Agent, MCP tools and compatible external ACP agents.|
> L119: Local Linux is unavailable on iPhone and iPad; use an SSH host for development commands. Git, LSP, debugging, Task

## 星数曲线

```mermaid
xychart-beta
    title "mobiledevloperlab/nimotecode 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-13", "2026-12-21"]
    y-axis "stars" 16 --> 23
    line [17, 18, 19, 20, 21, 22, 22]
```

2026-11-22 17 → 2026-12-21 22（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6a9a4e8b429b` · [字段定义](../../DATASET.md)*
