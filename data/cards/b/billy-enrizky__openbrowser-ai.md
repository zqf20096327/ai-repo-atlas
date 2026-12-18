# billy-enrizky/openbrowser-ai

⭐ 455 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://docs.openbrowser.me/) · 个人维护

**用 LLM 写 Python 代码驱动的浏览器自动化框架**

面向需要自动化网页操作的开发者：框架通过 CDP 直接与 Chrome 通信，CodeAgent 架构让 LLM 在持久命名空间中编写并执行 Python 代码，自主完成页面导航、交互与信息提取。提供 CLI 守护进程、批量抓取、工作流录制回放、视频录制（ffmpeg）、MCP Server 供 Claude Desktop/Claude Code 等接入，并内置网页搜索与 CAPTCHA 处理流程（本地识别或外接 2Captcha/CapSolver）。支持 15 家 LLM 提供商；托管云版（cookie 存储与定时任务）需等待名单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CodeAgent 架构：LLM 编写的 Python 代码在持久命名空间中执行
- 直接 CDP 通信，支持截图视觉理解与原生网页搜索
- MCP Server 可接入 Claude Desktop、Claude Code、Codex 等 AI 助手
- CAPTCHA 检测/等待/求解流程，本地 Whisper 转写音频挑战无需 API key

## 适用场景

- 自动化抓取电商商品页面数据
- 自动填写表单、预订航班等网页操作流程
- 录制并回放浏览器会话，导出为 Jupyter notebook 或爬虫代码
- 给 Claude Code 等助手加浏览器操作能力（MCP）

## 场景标签

`浏览器自动化` `网页抓取` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L38: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L48: - **CodeAgent Architecture** - LLM writes Python code in a persistent Jupyter-like namespace for browser automation
> L53: - **MCP Server** - Model Context Protocol for Claude Desktop, Claude Code, Codex, OpenCode, and other AI assistants

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 262 --> 472
    line [279, 280, 290, 334, 379, 405, 421, 437, 448, 450, 453, 455]
```

2026-11-19 279 → 2026-12-18 455（+176）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `fd374964b451` · [字段定义](../../DATASET.md)*
