# billy-enrizky/openbrowser-ai

⭐ 468 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://openbrowser.me/) · 个人维护

**LLM 写 Python 代码驱动的智能浏览器自动化框架**

基于 CDP 直连与 CodeAgent 架构的浏览器自动化框架：LLM 在持久命名空间中编写 Python 代码来导航、交互并从网页提取信息。支持截图视觉理解、原生网页搜索、15 个 LLM 提供商、MCP 服务器、CLI 守护进程与附加已有 Chrome、批量抓取、工作流录制与视频录制、插件系统（8 个引导技能）。CAPTCHA 检测与求解为可选交接，提供本地无密钥路径与授权远程打码服务。MIT 许可，需 Python 3.12+。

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
- 直连 Chrome DevTools Protocol（CDP）通信
- MCP Server 支持 Claude Desktop、Claude Code、Codex 等 AI 助手接入
- CAPTCHA 检测与可选求解（本地 interactive/reCAPTCHA 音频、2Captcha/CapSolver）

## 适用场景

- 自动抓取电商商品页面数据
- 自动填写网页表单与预订流程
- 将浏览器会话录制导出为 Jupyter notebook 或爬虫代码
- 通过 MCP 让桌面 AI 助手操作浏览器

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L44: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L54: - **CodeAgent Architecture** - LLM writes Python code in a persistent Jupyter-like namespace for browser automation
> L58: - **15 LLM Providers** - OpenAI, Anthropic, Google, Groq, AWS Bedrock, Azure, Ollama, DeepSeek, Cerebras, OpenRoute

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 261 --> 486
    line [279, 280, 290, 334, 379, 405, 421, 437, 448, 450, 453, 455, 456, 457, 456, 457, 460, 463, 465, 466, 468, 468]
```

2026-12-03 279 → 2027-01-02 468（+189）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `d414e921170c` · [字段定义](../../DATASET.md)*
