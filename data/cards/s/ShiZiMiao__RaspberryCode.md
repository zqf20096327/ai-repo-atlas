# ShiZiMiao/RaspberryCode

⭐ 5 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/ShiZiMiao/RaspberryCode) · 个人维护 · 中文 README

**给开发者的 AI 编程工作台：桌面应用+终端 Agent**

包含 Electron 桌面客户端、HTTP/WebSocket 后端、共享 UI，以及 Agent CLI 与 TUI 运行时的 monorepo。桌面版经 pnpm 初始化并构建后运行；命令行版打包为 tar.gz 发行包，由 install.sh 安装并创建 raspberrycode 命令，无参数进入 TUI。支持 SSH/WSL 远程工作区连接（资源经 SFTP 上传）、UI 插件机制、Provider 配置文件、遥测端点可关闭，安装目录与命令目录可通过环境变量修改。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面应用与终端 Agent（TUI/CLI）双形态，统一 raspberrycode 命令入口
- 支持 SSH/WSL 远程项目连接，资源经 SFTP 上传
- UI Plugin 机制，提供 Excalidraw 画布协作示例
- 发行包含版本索引 latest.json、install.sh 与 sha256 校验

## 适用场景

- 在桌面应用中让 AI Agent 完成编程任务
- 在终端通过 TUI 或 CLI 非交互方式调用编程 Agent
- 连接 SSH/WSL 远程环境开发项目
- 自托管发行包并自定义下载与遥测端点

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L7: RaspberryCode 是 AI 编程工作台，提供桌面应用和终端 Agent。本仓库包含客户端、后端服务、共享 UI，以及 Agent CLI 与运行时源码。
> L68: 命令行发行包包含 TUI 和 Agent，统一使用 `raspberrycode` 启动：无参数进入 TUI；其他参数交给 Agent CLI 处理。在本机运行，无需 Electron。

## 星数曲线

```mermaid
xychart-beta
    title "ShiZiMiao/RaspberryCode 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-02 3 → 2026-12-11 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `d71939c11255` · [字段定义](../../DATASET.md)*
