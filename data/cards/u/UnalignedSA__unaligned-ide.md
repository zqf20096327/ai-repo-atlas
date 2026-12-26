# UnalignedSA/unaligned-ide

⭐ 3 · Rust · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/UnalignedSA/unaligned-ide) · [官网](https://unaligned.pw/) · 个人维护

**面向 AI 编程的开源代码编辑器，可接任意模型**

Zed 编辑器的分支，用 Rust 编写、GPU 渲染，采用 VS Code 风格布局（活动栏、资源管理器、标签页、底部终端）。核心 AI 机制是一个聊天面板，含 Agent（读写文件、运行命令）与 Ask 两种模式，每次编辑可逐文件审阅或撤销；模型接入支持 Unaligned API、订阅账号、自有密钥与本地模型。提供 Windows 安装包、macOS DMG、Linux AppImage，也可从源码构建；当前为 0.1.3 预发布版，Windows/Linux 包标注为实验状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个连接屏幕接入四类模型来源：Unaligned、订阅、自有密钥、本地模型，可按会话切换
- Agent 模式可读写文件并运行命令，所有编辑支持审阅、保留或撤销
- SSH 服务器面板：浏览远程文件、终端与 AI 均在服务器上执行
- 无账号、无遥测、无崩溃报告，更新经项目自有密钥签名校验

## 适用场景

- 想用一个编辑器同时接 API key、订阅账号和本地模型写代码
- 通过 SSH 在远程 Linux 服务器上编辑项目并让 AI 参与
- 在无遥测的环境里使用带 AI 助手的代码编辑器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: Unaligned IDE is a free code editor built around one idea: coding with AI should be simple. One chat panel, one scr
> L45: - **One chat, two modes.** *Agent* reads and edits your files and runs commands. *Ask* only answers.
> L57: - **Everything a real editor needs,** from Zed's editor underneath: language servers, git, terminal, debugger, proj

## 星数曲线

```mermaid
xychart-beta
    title "UnalignedSA/unaligned-ide 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d4edab5db51a` · [字段定义](../../DATASET.md)*
