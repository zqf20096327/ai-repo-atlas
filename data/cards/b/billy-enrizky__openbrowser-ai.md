# billy-enrizky/openbrowser-ai

⭐ 466 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://openbrowser.me/) · 个人维护

**LLM 驱动的浏览器自动化框架，写代码操作网页**

基于 CDP（Chrome DevTools Protocol）与 CodeAgent 架构的浏览器自动化框架：LLM 在持久命名空间中编写 Python 代码，自主导航、交互并提取网页信息。支持 15 个 LLM 提供商、截图视觉理解、原生网页搜索、CAPTCHA 检测与移交、CLI 守护进程、批量抓取、会话录制导出为 Jupyter notebook 或爬虫代码，并提供 MCP Server 供 Claude Desktop 等助手接入。通过安装脚本部署，要求 Python 3.12+；托管云版（cookie 保存、定时任务）需加入 waitlist。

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

- CodeAgent 架构：LLM 在持久 Jupyter 式命名空间中写 Python 代码操作浏览器
- 直连 CDP 通信，并提供 Claude Code 插件与 8 个引导技能包
- 本地 CAPTCHA 分类与移交，支持 2Captcha/CapSolver 或本地 Whisper 音频方案
- 工作流录制可回放并导出为 Jupyter notebook 或 API 爬虫代码

## 适用场景

- 让 LLM 自主完成网页表单填写与信息抓取
- 批量并发抓取多个 URL，无需启动浏览器也可运行
- 为 Claude Desktop/Claude Code 等助手提供浏览器操作 MCP 能力
- 录制浏览器会话并导出为可复用的爬虫代码

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L44: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L58: - **15 LLM Providers** - OpenAI, Anthropic, Google, Groq, AWS Bedrock, Azure, Ollama, DeepSeek, Cerebras, OpenRoute

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 261 --> 484
    line [279, 280, 290, 334, 379, 405, 421, 437, 448, 450, 453, 455, 456, 457, 456, 457, 460, 463, 465, 466]
```

2026-12-01 279 → 2026-12-31 466（+187）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `4801ef44f2e6` · [字段定义](../../DATASET.md)*
