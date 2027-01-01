# billy-enrizky/openbrowser-ai

⭐ 468 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://openbrowser.me/) · 个人维护

**让 LLM 写代码自主操作浏览器的自动化框架**

OpenBrowser 是一个浏览器自动化框架：结合 Chrome DevTools Protocol（CDP）直连与 CodeAgent 架构，LLM 在持久命名空间中编写并执行 Python 代码，以导航、交互和提取网页信息。功能包括原生网络搜索、截图视觉理解、CAPTCHA 本地检测与人工/服务商交接、CLI 守护进程、批量抓取、会话录制与 Jupyter/爬虫代码导出、MCP Server 接入 Claude Desktop 等助手。安装需 Python 3.12+，提供 macOS/Linux/Windows 一键安装脚本；托管云版（cookie 保存、定时任务）需加入等待名单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CodeAgent 架构：LLM 在持久命名空间写 Python 代码驱动浏览器
- 直接 CDP 通信与截图视觉理解
- 支持 15 个 LLM 提供商，含 Ollama/AWS Bedrock 等本地与云后端
- CAPTCHA 检测与本地 solve、人工交接、2Captcha/CapSolver 接入

## 适用场景

- 自动抓取电商商品信息并批量处理多个 URL
- 让 AI 助手通过 MCP 完成网页表单填写与端到端测试
- 录制浏览器操作流程并导出为 Jupyter 笔记本或爬虫代码
- 对已登录的 Chrome 页面执行一次性自动化脚本

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L44: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L58: - **15 LLM Providers** - OpenAI, Anthropic, Google, Groq, AWS Bedrock, Azure, Ollama, DeepSeek, Cerebras, OpenRoute
> L59: - **MCP Server** - Model Context Protocol for Claude Desktop, Claude Code, Codex, OpenCode, and other AI assistants

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 261 --> 486
    line [279, 280, 290, 334, 379, 405, 421, 437, 448, 450, 453, 455, 456, 457, 456, 457, 460, 463, 465, 466, 468]
```

2026-12-02 279 → 2027-01-01 468（+189）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `15ca99ef3d98` · [字段定义](../../DATASET.md)*
