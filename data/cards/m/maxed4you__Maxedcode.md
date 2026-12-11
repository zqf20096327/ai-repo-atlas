# maxed4you/Maxedcode

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/maxed4you/Maxedcode) · [官网](https://www.npmjs.com/package/maxedcode) · 个人维护

**Windows 优先的本地模型编码 Agent：CLI、应用窗口与浏览器扩展**

面向本地与 OpenAI 兼容 API 的开源编码 Agent，可读写项目文件、执行 PowerShell 与 Python、搜索文件与网页、维护会话记忆。以三种形态提供：带终端与浏览器的桌面应用、任意终端中的 CLI（含 --print 无头模式用于脚本与 CI）、Chrome/Edge 浏览器扩展。针对小模型与 32k 小上下文做优化：提示字节级稳定以复用本地服务器缓存、修复损坏的工具调用、自动压缩长会话；Windows 下无需 WSL，提供 PowerShell 脚本、npm 与安装包三种安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种交付形态：桌面应用、CLI、浏览器扩展
- prompt 字节级稳定使本地服务器复用 prompt cache
- 32k 上下文可运行：仓库地图令牌预算、长会话自动压缩
- 按模式分级的安全机制：Plan/Manual/Accept edits/Auto 与受保护路径

## 适用场景

- 在自家 PC 的小模型上运行编码助手
- 无 WSL 的 Windows 环境做终端编码自动化
- 通过 --print 输出把 Agent 接入脚本与 CI
- 在浏览器侧栏中让 Agent 配合当前网页工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: An open-source coding agent for local models and OpenAI-compatible APIs, including NVIDIA NIM. It reads and edits yo
> L10: big one in the cloud. It works with LM Studio, Ollama, llama.cpp, vLLM, Jan, Strata, a server on another PC in your
> L16: - **maxedcode app**: its own window with chats, projects, a real terminal and a browser

## 星数曲线

```mermaid
xychart-beta
    title "maxed4you/Maxedcode 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-11 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e93256a5f679` · [字段定义](../../DATASET.md)*
