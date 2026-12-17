# kivio-app/kivio

⭐ 688 · Rust · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/kivio-app/kivio) · [官网](https://kivio-desktop.xyz) · 个人维护 · 中文 README

**本地多 CLI 编排桌面工作台：统一调度编码 CLI 并附屏幕 AI 工具**

基于 Tauri 的 macOS/Windows 桌面应用，把本机已有的 Claude Code、Codex、OpenCode 等 10 款编码 CLI 收进统一工作台，提供顶栏切换、跨代理派工、Git Worktree 隔离与行级 Diff 审查；内置纯 Rust Agent 引擎，支持 32 路并发子代理。另提供常驻托盘的翻译、截图 OCR 与 Lens 视觉问答，以及数字员工、IM 渠道接入、节点自动化与论文精读扩展。数据保存在本机，需自带 API Key 或订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动探测并调度 10 款本地编码 CLI，支持导入原生会话续聊
- 纯 Rust 内置 Agent 引擎，最高 32 路并发子代理
- 托盘常驻的翻译、截图 OCR 与 Lens 视觉问答
- 13 大 IM 平台消息渠道接入与节点自动化画布

## 适用场景

- 在同一个工作台切换使用已装的多个编码 CLI 并互相派工
- 用全局热键对屏幕内容做翻译、OCR 或视觉提问
- 通过飞书/微信/Telegram 等渠道远程接入数字员工

## 场景标签

`编码 Agent` `OCR` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L20: 不必替换本机已装好的 Claude Code、Codex 或 Antigravity——Kivio 用一个 **~33 MiB** 的原生桌面应用，把 **10+ 本地编码 CLI 调度与跨代理派工**、**纯 Rust 内置 A
> L49: 除编排外部 CLI 代理外，Kivio 内置自研纯 Rust 引擎 `kivio-agent-sdk`。直接使用 API Key、中转服务或本地模型（Ollama / vLLM / LM Studio）时，内置运行时的工具循环与最

## 星数曲线

```mermaid
xychart-beta
    title "kivio-app/kivio 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 611 --> 695
    line [618, 642, 644, 651, 657, 672, 679, 688]
```

2026-12-09 618 → 2026-12-17 688（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bebe6f567add` · [字段定义](../../DATASET.md)*
