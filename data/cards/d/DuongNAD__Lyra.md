# DuongNAD/Lyra

⭐ 14 · Rust · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/DuongNAD/Lyra) · 个人维护 · 中文 README

**Windows 本地优先桌面 AI 助手：语音、记忆与桌面自动化**

面向 Windows 10/11 x64 的桌面助手，由三部分组成：Rust 引擎（llama.cpp 聊天、语音转文本、语音合成、记忆、屏幕捕获与桌面自动化）、Tauri v2 壳（同进程嵌入核心）、Vue 3 界面（VRM/Live2D 虚拟形象小组件与仪表盘）。LLM、语音与嵌入模型默认在本地运行，数据存于本地 SQLite 并用 AES-256-GCM 加密。项目标注 under development，尚未发布任何 release；需 Rust 1.91+、Node.js 20+、C++ 构建工具与 LLVM/Clang 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地运行 GGUF 聊天模型（llama.cpp 进程内）与流式语音识别、语音合成链路
- sqlite-vec + FTS5 + 图检索的长期记忆，嵌入模型缺省时自动关闭
- 91 个内置 MCP 工具与外部 MCP 服务器接入（opt-in）
- 桌面自动化（computer use）带 Bounded 权限模式与 Escape 急停开关

## 适用场景

- 在本地桌面通过语音或文字与 AI 助手对话
- 让助手读取屏幕内容回答视觉问题
- 通过 MCP 工具调用与桌面自动化执行本机操作

## 场景标签

`AI 助手` `Agent 记忆` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3:  *A local-first desktop assistant for Windows*
> L9: Lyra (formerly called LIVA) is a desktop assistant for Windows 10/11 x64. The project was renamed; code, crates, env
> L11: - **`liva-native-core`** — a Rust engine for chat (llama.cpp), speech-to-text, text-to-speech, memory, screen captu

## 星数曲线

```mermaid
xychart-beta
    title "DuongNAD/Lyra 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-19", "2026-12-20"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-12 13 → 2026-12-20 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `948fb4031bc7` · [字段定义](../../DATASET.md)*
