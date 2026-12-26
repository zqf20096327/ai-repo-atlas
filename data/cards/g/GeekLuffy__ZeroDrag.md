# GeekLuffy/ZeroDrag

⭐ 42 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/GeekLuffy/ZeroDrag) · [官网](https://zerodrag.pro) · 个人维护 · 中文 README

**Windows/Linux 语音+屏幕桌面 computer-use agent，Rust 单文件**

用纯 Rust 编译为单个可执行文件的桌面语音与屏幕操作 agent：按住 Right Ctrl 语音输入或持续监听，常规指令走本地 <50ms 快速路径（0 API 调用），复杂步骤经 2-slot Fast/Smart 模型路由调用 LLM。通过 IUIAutomation/SendInput 驱动 Windows UI，Linux 走 X11/Wayland 后端。内置 DPAPI 密钥加密、截图前密码涂黑、4 级风险确认门、双 Esc 急停，以及 9 个 stdio 工具的内置 MCP 服务器。提供 Windows/Linux 二进制下载与源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地快速路径执行日常指令，不经云端往返
- BYOK 云端密钥 + 离线 Ollama/LM Studio/vLLM 本地端点
- 截图编码前密码涂黑与 4 级风险确认门、双 Esc 急停
- 内置 MCP 服务器（--mcp，9 个 stdio 工具）

## 适用场景

- 语音口令直接操控 Windows/Linux 桌面完成应用、媒体、窗口操作
- 本地离线环境下运行不依赖云端的桌面 agent
- 需要截图脱敏与操作确认的自动化任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13:  A fast, open-source Windows 11 &amp; Linux x86_64 alternative to OpenAI Skydive — a voice-and-screen desktop compu
> L87: |**Cloud BYOK (Gemini / OpenAI / Anthropic / OpenRouter)**|Password-redacted frames + prompt text|Your configured A

## 星数曲线

```mermaid
xychart-beta
    title "GeekLuffy/ZeroDrag 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 25 --> 43
    line [26, 38, 42]
```

2026-12-23 26 → 2026-12-26 42（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `de362ce69b47` · [字段定义](../../DATASET.md)*
