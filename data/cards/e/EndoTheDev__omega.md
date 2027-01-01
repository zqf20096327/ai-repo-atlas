# EndoTheDev/omega

⭐ 14 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/EndoTheDev/omega) · 个人维护

**自托管 AI 助手：读文件、执行命令、编辑代码，多形态交付**

Go 编写的自托管 AI 助手，读取文件、运行命令并编辑代码，对接 LLM 提供方并实时流式输出；单一二进制提供三种形态：CLI agent 循环（首-run 引导设置向导）、`omega serve` 提供的 webui（VS Code 式可拖拽面板、会话管理、终端、文件管理器、审批门、看板）以及 Windows/macOS 原生桌面应用。对话可分支，风险 shell 命令需过审批门，多个命名 agent 并行运行，会话可仅存内存。README 明确警告 shell 工具执行 LLM 生成的命令且无沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一二进制三种形态：CLI、webui、Windows/macOS 桌面应用
- webui 内嵌终端、文件管理器、浏览器、审批门与看板，无需独立前端
- 对话分支：每次重试生成可切换的兄弟变体
- 风险 shell 命令审批门，聊天可设为仅内存的临时会话

## 适用场景

- 自托管环境中运行可读写文件、执行命令的终端 AI 助手
- 通过浏览器或桌面应用管理多个持久化 agent 会话
- 对 LLM 生成的 shell 命令做审批把关
- 多实例部署后在桌面端切换连接不同 omega 实例

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: omega is an AI assistant that reads files, runs
> L12: faces: a plain CLI agent loop (first run walks you through setup), a
> L13: served webui, and a native desktop app for Windows and macOS - persistent

## 星数曲线

```mermaid
xychart-beta
    title "EndoTheDev/omega 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-23", "2027-01-01"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-03 12 → 2027-01-01 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `cfe7792382fa` · [字段定义](../../DATASET.md)*
