# TheSolai/MyHeritic

⭐ 17 · Python · AGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/TheSolai/MyHeritic) · [官网](https://amrree.gumroad.com/l/myheritic) · 个人维护

**Apple Silicon 本地 LLM 消融解锁与 26 工具自主 Agent 工作台**

面向 Apple Silicon Mac 的终端 TUI 应用，由两部分组成：基于 p-e-w/heretic 的 6 模式并行消融管线（/crack，Plans A–G），对本地 Ollama/MLX/GGUF/HF 模型执行去限制处理并支持导出；以及一个带 26 个内置工具（文件读写、shell/Python 执行、网页搜索下载、macOS 管理、To-Do 校验）的全权限自主 Agent，含 Read-Before-Mutate 守卫与反循环熔断。源码以 AGPL-3.0 公开，付费购买打包安装档与更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 模式并行消融管线（/crack）支持量化 Ollama blob 与 PyTorch 无法直接加载的 GGUF 架构
- 26 个内置工具的自主 Agent，含 To-Do 清单与磁盘级验证门
- 自动扫描 Ollama/MLX/GGUF/Hugging Face 本地模型并缓存消融徽章
- 自动匹配最多 58+ 个 OpenClaw 技能并注入运行

## 适用场景

- 在 Mac 本地对受限模型运行去限制消融并导出
- 让自主 Agent 代为执行文件编辑、命令运行与多步骤任务
- 用单一 TUI 管理本地多格式模型会话

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: ### **Autonomous 26-Tool Local AI Agent + 6-Mode Parallel Model Unlocker for Apple Silicon**
> L19: Most local LLM tools give you either **a raw CLI script** or **a passive chat box that only talks**. **MyHeritic** 
> L96: - **macOS (Apple Silicon M1–M4 Max recommended)** or Linux/WSL with Python `3.10+`

## 星数曲线

```mermaid
xychart-beta
    title "TheSolai/MyHeritic 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-25"]
    y-axis "stars" 4 --> 18
    line [5, 9, 11, 14, 15, 16, 17, 17]
```

2026-12-02 5 → 2026-12-25 17（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `d8ceb2f47b27` · [字段定义](../../DATASET.md)*
