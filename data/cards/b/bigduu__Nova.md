# bigduu/Nova

⭐ 31 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/bigduu/Nova) · [官网](https://bigduu.github.io/Pavilion/) · 个人维护 · 中文 README

**让 AI agent 操作桌面应用的 Rust MCP 服务器**

跨平台（macOS/Windows/Linux）Rust 编写的 computer-use MCP 服务器：通过 AX/UIA 读取与操作窗口控件，配合截图、OCR、指针键盘输入、剪贴板，经 stdio 或 HTTP 暴露给 MCP 客户端。自带 Nova Live 悬浮助手与 nova agent 工具规划，动作执行前需用户确认，快照单次有效并在执行后复核窗口与控件。支持 OpenAI 兼容 API、本地 Ollama/LM Studio 预设与本地模型（含 SHA-256 校验），本地模型不提供工具规划。需 Node.js 18+，Linux 需 X11/Wayland 桌面包。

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

- 通过 MCP（stdio/HTTP）向 Cursor、Claude Desktop 等客户端暴露桌面控制工具
- AX/UIA 控件读取与激活，快照单次使用并在激活前复核窗口与控件
- 本地模型支持：Qwen/Dexter/VLX 下载、SHA-256 校验与本地推理，Ollama/LM Studio 预设
- 动作执行需确认，--local-only 支持离线窗口操作，语音输入音频留在设备

## 适用场景

- 让 MCP 客户端代理读取窗口控件并执行点击、输入操作
- 本地预览自然语言桌面任务后再批准执行
- 用悬浮助手以语音或文字发起桌面操作
- 在离线环境下用本地模型做窗口定位与目标检查

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Nova gives AI agents access to the apps on your desktop. Ask **Nova Live** to find a button, confirm the click, and 
> L42: For Cursor or Claude Desktop, add this entry to the client's MCP configuration. Connect only trusted clients. Direc

## 星数曲线

```mermaid
xychart-beta
    title "bigduu/Nova 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-25"]
    y-axis "stars" 24 --> 32
    line [25, 26, 28, 27, 29, 31]
```

2026-11-26 25 → 2026-12-25 31（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `311796c618ce` · [字段定义](../../DATASET.md)*
