# lymvista/DeskDive

⭐ 3,115 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/lymvista/DeskDive) · [官网](https://lymvista.github.io/DeskDive/) · 组织维护 · 中文 README

**给开发者与桌面用户的 Rust 开源桌面 AI 自动化与屏幕控制工具**

编译为单个约 17 MB Rust 二进制的桌面自动化工具，提供本地屏幕捕获（1080p p50 5.74 ms）、桌面点击执行与语音/文本交互，支持接入 DeepSeek、Gemini Live、Ollama 或任意 OpenAI 兼容 API 作为规划模型；通过 `deskdive mcp` stdio JSON-RPC 服务器暴露桌面观察与受门控动作，可挂接 Claude Code、Codex、Cursor、OpenCode。内置物理接管暂停、双 Escape 停止、破坏性点击本地 Confirm 门控；默认运行时无 CUDA 依赖，支持 AMD GPU、Apple Silicon 与 CPU 机器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `deskdive mcp` stdio JSON-RPC 服务器，暴露 desktop_observe/desktop_act 等 6 个工具
- 任意模型可插拔：DeepSeek、Gemini Live、Ollama、OpenAI 兼容 API，本地 GPU worker 可选
- 安全门控：物理鼠标/键盘接管暂停、双 Escape 停止、破坏性点击需本地 Confirm
- 单文件二进制、零 CUDA 依赖，Windows/macOS/Linux 提供发布包

## 适用场景

- 让 AI 检查打开的窗口、总结 UI 报错、跨桌面应用填表
- 把编码 agent 通过 MCP 指向实时浏览器以复现并验证布局修复
- 用本地 Ollama + Whisper 离线运行，屏幕帧与音频不出本机

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L39: DeskDive compiles to a single **~17 MB** native Rust binary with no Electron or Chromium shell. Local desktop opera
> L131: `deskdive mcp` exposes desktop observation, gated actions, and overlays over newline-delimited JSON-RPC on `stdin`
> L158: - **Local `Confirm` lock**: Destructive clicks freeze in `Reviewing` until you physically click `Confirm` on the l

## 星数曲线

```mermaid
xychart-beta
    title "lymvista/DeskDive 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 3412
    line [140, 2104, 3115]
```

2026-12-17 140 → 2026-12-19 3,115（+2,975）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `5298505c3474` · [字段定义](../../DATASET.md)*
