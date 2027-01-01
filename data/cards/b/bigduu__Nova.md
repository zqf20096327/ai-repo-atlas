# bigduu/Nova

⭐ 32 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/bigduu/Nova) · [官网](https://bigduu.github.io/Pavilion/) · 个人维护 · 中文 README

**让 AI agent 检查和操作 macOS/Windows 桌面应用的 Rust MCP 服务器**

以 Rust 编写的跨平台 computer-use MCP 服务器，提供 macOS AX 与 Windows UIA 无障碍接口读取、截图、OCR、指针与键盘输入、剪贴板操作，通过 stdio 与 HTTP 两种方式暴露。可通过 npm 安装 CLI，也可作为 MCP 服务器接入 Cursor、Claude Desktop 等客户端；内置悬浮助手 nova live 与 nova agent，模型可选用 OpenAI 兼容 API、本地 Ollama/LM Studio 或内置本地模型（Qwen/Dexter/VLX），操作前需逐条确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 AX/UIA 无障碍读取、截图、OCR 与指针键盘输入等桌面操作工具
- stdio 与 HTTP 双协议，附 Cursor/Claude Desktop 的 MCP 配置示例
- 模型中心支持 OpenAI 兼容 API、本地 Ollama/LM Studio 预设与本地模型下载校验
- 本地语音输入：macOS 用系统语音识别，可选离线 Whisper（需 CMake 编译）

## 适用场景

- 让 MCP 客户端里的 agent 读取窗口控件并执行点击输入
- 用悬浮助手通过自然语言完成本地桌面任务并逐步确认
- 为桌面自动化 agent 搭配本地模型实现离线控制定位

## 场景标签

`GUI 自动化` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L5: Nova gives AI agents access to the apps on your desktop. Ask **Nova Live** to find a button, confirm the click, and 
> L36: For Cursor or Claude Desktop, add this entry to the client's MCP configuration. Connect only trusted clients. Direc
> L41:     "nova": { "command": "npx", "args": ["-y", "@bigduu/nova"] }

## 星数曲线

```mermaid
xychart-beta
    title "bigduu/Nova 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 24 --> 33
    line [25, 26, 28, 27, 29, 31, 32, 32]
```

2026-12-02 25 → 2027-01-01 32（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `da3a8cb07950` · [字段定义](../../DATASET.md)*
