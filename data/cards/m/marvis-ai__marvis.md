# marvis-ai/marvis

⭐ 33 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/marvis-ai/marvis) · [官网](https://getmarvis.com) · 组织维护

**桌面隐私优先 AI 助手：看屏幕、听会议、本地留存数据**

基于 Tauri 2 + Rust + React 的桌面悬浮助手，以半透明常驻条形式运行于 macOS/Windows/Linux。核心功能：截取屏幕帧连同提问发送给所选 LLM 并流式返回答案、双通道会议录音转写（麦克风+系统音频）与每 5 轮滚动摘要、带审批卡的工具调用（剪贴板/URL/MCP stdio 服务器）。敏感逻辑（捕获、音频、密钥、存储）由 Rust 核心持有，数据存于本地 SQLite，无账号无云同步。需自行配置至少一个 provider（API key 或 Ollama 守护进程）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 屏幕帧入内存环形缓冲（约 60 秒/120 帧），API 路径不落盘
- 双通道会议转写与说话人标签，每 5 轮生成 AI 摘要
- 多 provider 故障转移链，支持 Ollama 免 API key 本地模型
- 工具调用带逐次审批卡（Allow once/Always/Deny），单回复上限 8 次

## 适用场景

- 开会时实时转写并获取摘要，数据留在本机
- 对着屏幕内容直接提问并获得流式回答
- 通过 MCP 服务器扩展助手可执行的工具

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L17: small translucent bar. It can see your screen (with your permission), hear
> L31: - **Ask** — type a question or press `Cmd`/`Ctrl+Enter`; Marvis grabs
> L48: - **Bring your own model** — OpenAI, Anthropic, Gemini, OpenRouter,

## 星数曲线

```mermaid
xychart-beta
    title "marvis-ai/marvis 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 29 --> 36
    line [35, 30, 31, 32, 33, 33]
```

2026-11-19 35 → 2026-12-18 33（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `bc7ad4ab3bd7` · [字段定义](../../DATASET.md)*
