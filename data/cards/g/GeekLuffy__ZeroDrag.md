# GeekLuffy/ZeroDrag

⭐ 38 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/GeekLuffy/ZeroDrag) · [官网](https://zerodrag.pro) · 个人维护

**Windows 11 语音+屏幕桌面 computer-use 代理（纯 Rust）**

面向 Windows 11 用户的语音与屏幕操作桌面代理：语音/文本指令经本地快速路径或云端 LLM 规划后驱动 UI Automation 执行点击、打开应用、媒体控制等操作。提供 Drive/Dry-Run/Guide 三种模式、四级风险门控、双击 Esc 紧急停止、截图前密码涂黑等安全机制；支持 BYOK 云端模型与 Ollama/LM Studio/vLLM 离线本地模型，内置 MCP server（9 个 stdio 工具）供外部客户端调用。以单个约 7.3 MB 的 Rust 可执行文件分发，也可从源码构建。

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

- 纯 Rust 单文件 ~7.3 MB .exe，本地快速路径 <50 ms 零 API 调用
- BYOK 接入 Gemini/OpenAI/Anthropic/OpenRouter 等，密钥经 Windows DPAPI 加密存储
- 本地 Ollama/LM Studio/vLLM 离线运行 + 截图编码前密码涂黑
- 内置 MCP server 暴露 9 个 stdio 工具（窗口枚举/UIA 快照/Gmail 草稿/Sheets 读写）

## 适用场景

- 在 Windows 上用语音指令控制应用、媒体音量和窗口操作
- 让代理自动操作桌面 UI，同时敏感窗口被涂黑保护
- 完全离线环境下用本地模型驱动桌面自动化
- 把桌面自动化能力以 MCP 工具形式暴露给其他客户端

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L11:  Talk. It drives Windows.
> L99: |**Local (Ollama / LM Studio / vLLM)**|100% offline via custom OpenAI-compatible URL|

## 星数曲线

```mermaid
xychart-beta
    title "GeekLuffy/ZeroDrag 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 25 --> 39
    line [26, 38]
```

2026-12-23 26 → 2026-12-25 38（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `68e88653d228` · [字段定义](../../DATASET.md)*
