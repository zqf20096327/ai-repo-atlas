# apache/maka

⭐ 6,124 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/apache/maka) · [官网](https://maka.apache.org) · 组织维护 · 中文 README

**本地优先的 AI agent 工作台：统一桌面/终端/iOS/Web 运行 agent 并完整留痕**

以单一 Rust Runtime Host 为核心的 AI agent 工作区，覆盖 macOS、Windows、Linux、iOS、终端与自托管 Web 六端，统一管理模型执行、权限、OS 沙箱与 SQLite 状态。每次运行、审批与工具调用以 append-only 日志记录，前端关闭后台任务继续执行。内置 70+ 模型接入、MCP/ACP 协议、浏览器与桌面自动化、Git worktree 并行 worker、六通道 IM 桥接与个人代理 Baka。桌面提供安装包，CLI 经 npm 安装；官方发布为 ASF 签名的源码包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust Runtime Host 统一六端，SQLite append-only 记录每次运行、审批与工具凭证
- 70+ 内置模型接入，含 Ollama/LM Studio 本地后端与 OpenAI/Anthropic 兼容端点
- 原生 GUI（AppKit/Direct2D/GTK4）零 Electron，终端内运行图形工作台
- Seatbelt/bubblewrap/MXC 逐命令 OS 沙箱隔离与出站网络白名单

## 适用场景

- 跨桌面与终端切换而不中断正在运行的 agent 任务
- 通过 IM（微信/飞书/钉钉等）接收审批并远程驱动本地工作区
- 用并行 worktree worker 分派多个编码代理处理同一仓库
- 审计 agent 的全部历史运行记录与工具调用凭证

## 场景标签

`GUI 自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L20: Most agent tools are either a thin chat box wrapped in Electron or a headless CLI that loses state the moment a ter
> L45: - **70+ Built-in Model Providers**: Anthropic, OpenAI, Google Gemini, DeepSeek, Kimi, MiniMax, Qwen, GLM, Groq, Ope

## 星数曲线

```mermaid
xychart-beta
    title "apache/maka 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5988 --> 6136
    line [6000, 6005, 6011, 6014, 6017, 6021, 6026, 6031, 6030, 6028, 6027, 6029, 6033, 6032, 6035, 6036, 6039, 6041, 6043, 6048, 6060, 6092, 6115, 6123, 6124]
```

2026-11-25 6,000 → 2026-12-24 6,124（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `46c2df25aaf5` · [字段定义](../../DATASET.md)*
