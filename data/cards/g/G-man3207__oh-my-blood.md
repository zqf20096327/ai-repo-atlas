# G-man3207/oh-my-blood

⭐ 10 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/G-man3207/oh-my-blood) · [官网](https://ohmyblood.com) · 个人维护

**终端里的极简 AI 编码 agent，用 Blood 语言写的单二进制 omb**

以 Blood 编程语言编写的终端编码 agent，命令为 omb，单个 6.6 MB 二进制安装到 ~/.local/bin，提供 Linux x86-64/arm64 与 macOS Apple Silicon 构建。运行时通过浏览器 OAuth 或 API key 登录多家模型服务，也可经 Claude Code 访问模型；模型可读写编辑文件、执行命令、运行有状态的 Python/JavaScript 单元、搜索网页、委派子 agent。提供会话保存与恢复、重试、流式渲染与快捷键界面。README 警告 Blood 处于早期 pre-alpha，TLS/密码学未经审计，且 omb 不经确认即执行模型命令与编辑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单个 6.6 MB 二进制，安装后可经 omb update 更新
- 模型可读写文件、执行前台/后台命令、运行保持状态的 Python/JS 单元、网页搜索与抓取
- 支持会话保存/恢复、速率限制重试、多登录方式（OAuth/API key/环境变量）
- 16 色与单色终端下有 ASCII 兼容的降级显示方案

## 适用场景

- 在终端中让 AI agent 直接完成编码、修 bug、重命名等任务
- 管理可恢复的多会话并与自己的其他 omb agent 通信
- 在低配机器或慢终端上运行一个编码 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A minimal coding agent for the terminal, written in Blood. The command is `omb`.
> L72: omb starts Claude Code to reach the model and does the rest itself, with its own tools; your Claude Code settings, 
> L160: The model can read, write, edit and search files, run commands in the foreground or background, run Python and Jav

## 星数曲线

```mermaid
xychart-beta
    title "G-man3207/oh-my-blood 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 11
    line [3, 6, 8, 9, 10, 10]
```

2026-12-25 3 → 2027-01-02 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `ac4586fa9dc6` · [字段定义](../../DATASET.md)*
