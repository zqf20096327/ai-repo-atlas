# AnnenkovLabs/flecten

⭐ 21 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/AnnenkovLabs/flecten) · 组织维护 · 中文 README

**给编程 agent 用的桌面 harness：边聊边干活加内置 IDE**

面向使用编程 agent 的开发者的桌面工作台，双平台角色分工：Talker 以亚秒级回复与用户对话，Worker 在后台读取文件、写补丁、并行运行子代理与测试。回复内嵌双向交互 HTML 卡片（离线沙箱、无网络访问），支持聊天分支、文件与 shell 命令回滚、热加载模块。Twin 从 Claude Code、Codex、Cursor 等本地历史导入示例学习用户风格并自动审查代码；搜索采用 AST + BM25，将声明置于测试/锁文件之上。版本 0.3.1 Beta，AGPL-3.0，支持 Windows/Linux/macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Talker/Worker 双通道架构：聊天不阻塞后台执行，支持中途纠偏
- 回复内嵌双向交互 HTML 卡片，点击直接传回模型，离线沙箱隔离
- Twin 从 10 种工具的本地历史导入，构建引用-backed 记忆与 114 条俚语词典
- AST + BM25 语义搜索与函数感知读取

## 适用场景

- 在单个窗口中与编程 agent 对话同时观察其后台编辑与测试
- 让 agent 回复中的表格/按钮点击直接驱动下一步执行
- 从 Claude Code、Cursor 等历史导入个人编码风格做自动审查
- 在大型代码库中让 agent 首轮命中目标函数定义

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10:  While Talker talks with you, Worker works for you.
> L95: Choose which local histories to import from Claude Code, Codex, Cursor, Oh My Pi, Kilo Code, DeepSeek Harness, Open
> L5:  Platforms: Windows, Linux, macOS

## 星数曲线

```mermaid
xychart-beta
    title "AnnenkovLabs/flecten 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 11 --> 22
    line [12, 13, 15, 16, 17, 18, 19, 20, 21, 21]
```

2026-12-02 12 → 2026-12-31 21（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `59a8d85fa1eb` · [字段定义](../../DATASET.md)*
