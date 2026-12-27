# billy-enrizky/openbrowser-ai

⭐ 460 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://docs.openbrowser.me/) · 个人维护

**LLM 驱动的浏览器自动化框架：用 CDP 与代码执行完成任务**

OpenBrowser 是浏览器自动化框架，结合 Chrome DevTools Protocol 直连与 CodeAgent 架构：LLM 在持久命名空间中编写并执行 Python 代码，自主导航、交互并提取网页信息。提供 CLI 守护进程、批量抓取、工作流录制（可导出 Jupyter 笔记本）、视频录制、MCP Server 接入 Claude Desktop/Claude Code 等 AI 助手，以及 8 个引导式技能的插件系统。需 Python 3.12+，安装脚本依次使用 uv/pipx/pip。托管版云端面板（cookie 保存、定时任务）需加入候补名单。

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

- CodeAgent 架构：LLM 在持久命名空间中写 Python 代码控制浏览器
- 直接 CDP 通信，支持无浏览器模式抓取与批量并发抓取
- MCP Server 支持接入 Claude Desktop、Claude Code、Codex 等 AI 助手
- CAPTCHA 检测与人机交接，本地 audio 通道用 Whisper 转录且免 API key

## 适用场景

- 自动化抓取电商商品页面数据
- 自动填写表单或预订流程
- 为 AI 助手提供浏览器操作能力（MCP）
- 录制浏览器工作流并导出为笔记本或爬虫代码

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L36: **AI-powered browser automation using CodeAgent and CDP (Chrome DevTools Protocol)**
> L38: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L53: - **MCP Server** - Model Context Protocol for Claude Desktop, Claude Code, Codex, OpenCode, and other AI assistants

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 18 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 261 --> 478
    line [279, 280, 290, 334, 379, 405, 421, 437, 448, 450, 453, 455, 456, 457, 456, 457, 460, 460]
```

2026-11-27 279 → 2026-12-27 460（+181）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `784c4c27605b` · [字段定义](../../DATASET.md)*
