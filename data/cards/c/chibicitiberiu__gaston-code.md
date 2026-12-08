# chibicitiberiu/gaston-code

⭐ 5 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/chibicitiberiu/gaston-code) · [官网](https://github.com/chibicitiberiu/gaston-code/blob/master/docs/GUIDE.md) · 个人维护

**Windows 98 原生 GUI 客户端：在老机器上运行 Claude Code**

由两部分组成：现代机器上运行 bridge（通过 Agent SDK 驱动 Claude Code），Windows 98 机器上运行原生 GUI 客户端，两者通过局域网内一条 TCP 连接通信。Win98 机器既是输入终端也是 agent 工作机，agent 可通过工具集执行命令、读写文件、编译运行程序，还可选开启屏幕读取与桌面控制。支持权限模式（Ask first/Free in work folder/Auto）、自动检测机器上的编译器与 shell 工具、会话文件夹镜像同步；另含可选的 gremote 远程控制组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Windows 98 原生 GUI 客户端 + 现代机 bridge，经 LAN 单 TCP 连接协作
- 工具集覆盖命令执行、文件读写、进程管理，可选屏幕查看与桌面控制
- 自动检测 Win98 机器上的编译器/shell（VC6、OpenWatcom 等）并附使用说明
- 权限模式控制工具调用是否需确认；gremote 提供脚本化远程控制

## 适用场景

- 在收藏的复古硬件上用自然语言写代码、编译并运行
- 让 agent 驱动真实 Windows 98 老机器完成 Win32 开发任务
- 通过 gremote 从脚本或 agent 远程操控另一房间里的 Win98 机器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A native Windows 98 GUI client for Claude Code.
> L7: through the Agent SDK and talks to a single executable on the Windows 98
> L281: The agent also has Claude Code's own tools (Read, Write, Edit, Bash, web

## 星数曲线

```mermaid
xychart-beta
    title "chibicitiberiu/gaston-code 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-06 3 → 2026-12-08 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `507fc87a6c31` · [字段定义](../../DATASET.md)*
