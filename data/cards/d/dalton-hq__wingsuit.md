# dalton-hq/wingsuit

⭐ 3 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/dalton-hq/wingsuit) · [官网](https://github.com/dalton-hq/wingsuit/releases/latest) · 组织维护

**在 Mac 多个应用中并行运行 AI 桌面代理的开源工具**

macOS 桌面代理应用（Swift 前端 + Rust 核心），可同时在 Safari、TextEdit、Chromium、Mail 等不同应用中运行多个代理：通过 macOS Accessibility 读取控件、截取窗口图像获取视觉上下文，再经 cua-driver 执行操作并复查结果。默认本地模型运行，无需 API key，也可接入 Claude/OpenAI/Gemini/OpenRouter 等云厂商实现单请求拆分给多代理。支持语音输入、代理面板暂停/停止、MCP 服务端供 Claude Code 等调用。立即执行发送/删除/支付类操作，Esc 双击可停止待处理任务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多代理并行操作不同 Mac 应用，单代理可暂停/停止
- 本地默认运行，语音与文字输入均无需 API key
- 提供 MCP 服务端，可被 Claude Code 等客户端调用
- 531 个基准用例覆盖语音、意图、界面操作与多步任务

## 适用场景

- 让代理同时在浏览器修页面、在编辑器写邮件草稿
- 把表格里的逾期发票编号整理进新文档
- 通过 Terminal 或 Claude Code 下发跨应用任务
- Windows 上用 Ollama 本地模型控制计算器等窗口

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Run AI agents in different Mac apps at the same time.
> L13: The venue changed. **One agent updates the event page in Chromium. Another drafts an email to 64 guests in TextEdit
> L147: The Swift app handles speech, shortcuts and overlays. It talks over a local Unix socket to the Rust core, which co

## 星数曲线

```mermaid
xychart-beta
    title "dalton-hq/wingsuit 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3eb6dad4a96e` · [字段定义](../../DATASET.md)*
