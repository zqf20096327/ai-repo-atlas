# Metixpro/Macron-Agent

⭐ 36 · Go · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Metixpro/Macron-Agent) · 组织维护

**面向个人用户的本地运行 AI 助手：桌面/TUI/Telegram 三端执行真实工具任务**

以 Go 编写的个人 AI agent，运行在用户自己的机器或服务器上，通过桌面应用、终端 TUI 与 Telegram 机器人三种界面操作真实工具：代码检查与编辑、运行测试、Git 管理、文档生成（Word/PPT/PDF/Excel、波斯语 RTL）、网页浏览（Playwright）、数据库只读查询、服务器管理。提供 80 个共享工具注册表、持久记忆（SOUL.md/USER.md/MEMORY.md/SQLite）、MCP 与插件管理、沙箱执行模式（Windows Job Objects/bubblewrap/Seatbelt）、多模型投票（MoA）与本地模型端点自动检测。支持波斯语/英语双语界面。安装提供 Windows 安装包、PowerShell 一键脚本与 curl 安装脚本。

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

- 桌面、终端 TUI、Telegram 三端共用同一引擎与 80 工具注册表
- 本地模型端点自动检测（Ollama/LM Studio/llama.cpp/vLLM），推理可完全留在本机
- 原生沙箱隔离（Windows Job Objects/bubblewrap/Seatbelt）与危险命令确认机制
- 持久记忆以可编辑文件存储（SOUL.md/MEMORY.md/skills/）

## 适用场景

- 在本机或服务器上用自然语言完成代码检查、测试与 Git 操作
- 通过 Telegram 私聊远程管理与操控自己的机器
- 构建波斯语 RTL 文档、OCR 与文件翻译
- 用安全工具（Wazuh/Wireshark/Trivy 等）做防御性审计

## 场景标签

`AI 助手` `浏览器自动化` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L6: A personal AI agent built in Go for Windows, Linux, and macOS — across Desktop, Terminal, and Telegram.
> L41: **مکرون (Macron Agent)** یک دستیار شخصی هوش مصنوعی ساخته‌شده با **Go** است که مستقیماً روی سیستم یا سرور خودت اجرا 

## 星数曲线

```mermaid
xychart-beta
    title "Metixpro/Macron-Agent 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 11 --> 38
    line [13, 15, 16, 17, 18, 22, 28, 35, 34, 35, 36, 36]
```

2026-11-20 13 → 2026-12-19 36（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `85eb31173adb` · [字段定义](../../DATASET.md)*
