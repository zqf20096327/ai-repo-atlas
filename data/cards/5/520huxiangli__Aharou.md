# 520huxiangli/Aharou

⭐ 41 · Kotlin · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/520huxiangli/Aharou) · 个人维护 · 中文 README

**把 AI 助手与 Coding Agent 装进 Android 手机的 Linux 开发环境**

Aharou 是 Android 平台的 AI 助手与编码 Agent 应用，Kotlin + Jetpack Compose 实现。Agent 可读写代码、执行命令、使用 Git 与内置浏览器；内置 Alpine（PRoot）Linux 环境与多标签终端，也可通过 SSH/SFTP 连接远程服务器作为执行环境。支持 MCP、技能与子代理扩展，配置写入需用户确认并提供审计与回滚。项目基于 AiCode 改造，GPL-3.0 许可，通过 GitHub Releases 分发 APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Coding Agent 可搜索代码、读写文件、执行命令
- 内置 Alpine（PRoot）Linux 环境与多标签终端，支持自定义 rootfs
- SSH/SFTP 远程执行环境与 Git 仓库操作
- MCP、技能与子代理扩展工作流

## 适用场景

- 在手机上让 Agent 帮我改代码、跑命令
- 连接远程 SSH 服务器在手机上操作项目
- 给 AI 配置人格文件定制聊天体验

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L15: Aharou 把 AI 助手和完整 Linux 开发环境装进手机。Agent 可以查看和修改代码、执行命令、使用 Git 与内置浏览器；你也可以连接远程 SSH 服务器，在手机上继续操作远程项目。
> L31: - **AI 对话与 Coding Agent**：连接多种模型服务，查看 Markdown、图片和思考过程；让 Agent 搜索代码、读写文件和执行命令。

## 星数曲线

```mermaid
xychart-beta
    title "520huxiangli/Aharou 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-09", "2026-12-16", "2026-12-25"]
    y-axis "stars" 36 --> 42
    line [37, 38, 39, 40, 41, 41]
```

2026-11-26 37 → 2026-12-25 41（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a30988bb65e2` · [字段定义](../../DATASET.md)*
