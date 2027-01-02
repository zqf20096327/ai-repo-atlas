# vibheksoni/skydive-sdk

⭐ 59 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/vibheksoni/skydive-sdk) · 个人维护

**本地重实现服务端，驱动 ChatGPT Skydive 电脑操作客户端配任意视觉模型**

概念验证项目：保留 ChatGPT 桌面应用中的 Skydive computer-use 客户端（屏幕/麦克风采集、鼠标键盘、WebRTC），本地重实现其闭源服务端（登录 JSON-RPC stub、账号 HTTP 服务、WebRTC realtime 服务），无需 ChatGPT 登录。提供 Python SDK（截图、输入动作、窗口操作、音频）、MCP server（17 个工具）与示例 agent loop，模型端点通过 config.json 指定。限制：仅 Windows 11 构建测试，OpenAI 移除对应安装包后需用本地已装副本打补丁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地重实现 Skydive 服务端：auth stub + 账号 HTTP + WebRTC realtime，无 ChatGPT 登录
- 支持 OpenAI 兼容端点（OpenRouter/Ollama/LM Studio/vLLM）、Anthropic、Gemini 及自定义 Python 函数
- mcp_server.py 将截图/点击/打字/语音等动作暴露为 MCP 工具
- SDK 提供 16 kHz PCM 音频与语音转写（stt_url）/TTS（tts_url）接口

## 适用场景

- 用本地或第三方视觉模型驱动 Windows 桌面自动化任务
- 把桌面操作能力通过 MCP 接入 Claude 等 agent 客户端
- 研究 computer-use 客户端与服务端的通信协议

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L37: - **Any model.** `config.json` accepts OpenAI-compatible endpoints (OpenRouter, Ollama, LM Studio, vLLM...), OpenAI
> L41: - **MCP ready.** `mcp_server.py` exposes the actions as MCP tools, so a model can look and act on the desktop tool 
> L164: `agent.py` is a reference loop built on the SDK: it sends the screenshot (and optionally the Windows control list)

## 星数曲线

```mermaid
xychart-beta
    title "vibheksoni/skydive-sdk 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 52 --> 60
    line [53, 59, 59]
```

2026-12-31 53 → 2027-01-02 59（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `434f0fceb815` · [字段定义](../../DATASET.md)*
