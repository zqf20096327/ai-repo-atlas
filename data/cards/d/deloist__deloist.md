# deloist/deloist

⭐ 4 · JavaScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/deloist/deloist) · [官网](https://deloist.com) · 组织维护

**Windows/Linux 本地优先多 Agent 桌面应用：用自有模型与订阅组建 AI 团队**

单文件原生 Rust 桌面应用（Windows 用 WebView2，Linux 用 WebKitGTK，另有 headless --server 二进制），在本地运行多个专属 AI Agent：同一会话 @-mention 交接任务、可视化画布编排定时多 Bot 工作流。接入 30+ 模型提供商与本地 Ollama/LM Studio，支持绑定已有 ChatGPT/Claude/Gemini 订阅并跟踪 5 小时/每周配额、限额时自动切换备用模型。风险操作（付款、删除、发消息）经应用层审批卡拦截；51 个即时通讯工具按动作粒度设权限；内置可见浏览器与本地离线语音识别；记忆为 Obsidian 兼容 Markdown 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 应用层强制的 Approval Card 审批卡，风险操作暂停等待确认
- 多 Agent 同线程协作、@-mention 交接、可视化工作流画布
- 复用已有 ChatGPT/Claude/Gemini 订阅并实时跟踪配额、自动故障切换
- 本地离线 STT 语音（约 0.6 GB 本地模型）与 Obsidian 兼容 Markdown 记忆

## 适用场景

- 在本地组建多 Agent 团队处理分析、检索、编码、报告等日常任务
- 让 Agent 定时执行每周报告等例行工作并在关键动作前请求批准
- 通过离线语音与屏幕截取向 Agent 下达指令
- 让 Agent 以细粒度权限规则操作 Telegram/WhatsApp 等即时通讯工具

## 场景标签

`多智能体` `AI 助手` `浏览器自动化` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Local-first AI agent team for Windows & Linux — built in Rust.**
> L8: Run a persistent team of AI agents on **your own models and subscriptions** (ChatGPT, Claude, Gemini, DeepSeek, Olla
> L32: **Deloist** is a **single native Rust desktop application** (WebView2 on Windows, WebKitGTK on Linux, plus a headle

## 星数曲线

```mermaid
xychart-beta
    title "deloist/deloist 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-18", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-13 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `dda7eb67adb8` · [字段定义](../../DATASET.md)*
