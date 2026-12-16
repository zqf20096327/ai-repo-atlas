# kivio-app/kivio

⭐ 688 · Rust · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/kivio-app/kivio) · [官网](https://kivio-desktop.xyz) · 个人维护 · 中文 README

**开发者的本地桌面工作台：统一编排 Claude Code 等编码 CLI**

基于 Tauri 的 macOS/Windows 桌面工作台，将本机已装的 10 款编码 CLI（Claude Code、Codex、OpenCode 等）纳入同一界面切换调用与代码差异审查，并内置自研纯 Rust Agent 引擎 kivio-agent-sdk，支持 32 路并发子代理。另含常驻托盘的翻译、截图 OCR、Lens 视觉问答，以及数字员工、消息渠道接入、节点自动化与论文精读扩展。数据保存在本机，无需注册账号；安装包为临时签名未公证，屏幕工具需授予辅助功能与屏幕录制权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动探测并编排 10 款本机编码 CLI，支持跨 CLI 派工与语音编排
- 内置纯 Rust Agent 引擎，最高 32 路并发子代理，独立引擎约 12 MiB
- 四重翻译模式（快速/选中/截图 OCR/替换翻译）与 Lens 屏幕取景问答
- 数字员工可挂载 13 类消息平台（飞书/企业微信/QQ/Telegram 等）

## 适用场景

- 在同一个界面切换使用本机多个编码 CLI 并审查代码改动
- 用内置 Agent 直接连 API Key 或本地模型执行任务
- 通过全局热键做屏幕翻译、截图 OCR 与视觉问答
- 把 Bot 接入 IM 平台实现远程派工与审批

## 场景标签

`编码 Agent` `OCR` · 领域:编码与开发

## 证据(README 行号)

> L5: **macOS / Windows 本地多 CLI 编排工作台 · 纯 Rust Agent 引擎 · 屏幕级 AI 助手**
> L42: - **支持 10 款外部 CLI 代理** — 自动探测本机 `Claude Code`、`Codex CLI`、`Antigravity`、`Gemini CLI`、`OpenCode`、`Grok CLI`、`Kimi CL
> L49: 除编排外部 CLI 代理外，Kivio 内置自研纯 Rust 引擎 `kivio-agent-sdk`。直接使用 API Key、中转服务或本地模型（Ollama / vLLM / LM Studio）时，内置运行时的工具循环与最

## 星数曲线

```mermaid
xychart-beta
    title "kivio-app/kivio 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 612 --> 685
    line [618, 642, 644, 651, 657, 672, 679]
```

2026-12-09 618 → 2026-12-16 679（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `2c2b43b85c5d` · [字段定义](../../DATASET.md)*
