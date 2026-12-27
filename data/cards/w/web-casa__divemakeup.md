# web-casa/divemakeup

⭐ 1,514 · Go · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/web-casa/divemakeup) · [官网](https://dive.makeup) · 组织维护 · 中文 README

**开源跨平台桌面 AI 伴侣：语音+屏幕标注驱动的 Computer Use 助手**

纯 Go 编写的可视化桌面 AI 教程与可控 Computer Use 伴侣，约 30 MB 内存、无 Electron，支持 macOS 14+、Windows 10/11 与 Linux（Wayland/X11）。通过截图进行视觉定位（48 元素 SoM grounding），提供语音到操作的实时执行、4 级安全模式（Full Auto/AI Auto/Ask First/Read-Only）、隔离审批进程与 0-LLM 撤销。模型侧采用 BYOK，接入多家云 API，并内置 5 后端本地引擎（llama-server、Ollama、LM Studio、Lemonade、oMLX）。提供 13 个 Ed25519 签名技能与 MCP 2.0（stdio/HTTP/SSE），从 GitHub Releases 下载安装包，源码构建需 Go 1.27.5。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音到操作与只读屏幕标注，默认只读、4 模式安全控制
- 5 后端本地 LLM 引擎（llama-server/Ollama/LM Studio/Lemonade/oMLX）与 BYOK 云端接入
- 13 个 Ed25519 签名桌面技能 + MCP 2.0（stdio 与 HTTP/SSE）
- 7 进程隔离架构：审批、Broker、监督与回放时间线

## 适用场景

- 让 AI 依语音指令在桌面上执行分步操作并实时预览
- 在本地模型/自有 API key 下运行 Computer Use 助手
- 通过 MCP 将桌面观测能力接入 Claude/Cursor 等宿主
- 对 AI 操作进行隔离审批与逐步审计回放

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15:  Open-source, cross-platform visual desktop AI tutor &amp; controllable Computer Use companion — built in 100% pure
> L81: |**Models &amp; Privacy**|**BYOK + 5-Backend Local `$0` Engine + CLI Bridges** — Qwen Omni, Gemini Live, OpenAI, MO
> L83: |**Ecosystem**|**13 Signed Visual Skills** (`dive.makeup/skills`) + **MCP 2.0** (`stdio` &amp; HTTP/SSE)|Closed plu

## 星数曲线

```mermaid
xychart-beta
    title "web-casa/divemakeup 星数(近 10 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 36 --> 1648
    line [170, 674, 987, 1167, 1295, 1335, 1386, 1431, 1472, 1514]
```

2026-12-18 170 → 2026-12-27 1,514（+1,344）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a90993e0c94f` · [字段定义](../../DATASET.md)*
