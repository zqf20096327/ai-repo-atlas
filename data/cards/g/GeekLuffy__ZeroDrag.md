# GeekLuffy/ZeroDrag

⭐ 63 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/GeekLuffy/ZeroDrag) · [官网](https://zerodrag.pro) · 个人维护

**给 Windows/Linux 用户的语音与桌面操作 agent，本地快速执行**

以单个 Rust 可执行文件分发的桌面 agent：用户通过语音或文本下达指令，程序驱动 Windows 11 与 Linux 桌面完成任务。常见命令走本地快速路径（零模型调用），复杂任务经 LLM 规划并以流式方式逐步执行；密钥存于 OS keyring，截图中密码字段在 JPEG 编码前涂黑；内置 stdio MCP 服务器提供 9 个桌面与 Google Workspace 工具。安装方式为下载预编译二进制或从源码 cargo 构建，需 Rust 与 VS C++ Build Tools。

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

- 约 5.6 MB 单二进制，常见命令走 <50 ms 本地快速路径（0 API 调用）
- BYOK 多后端：Gemini/Anthropic/OpenAI/OpenRouter 及 Ollama/LM Studio/vLLM 等本地端点
- 密钥存 OS keyring，密码字段在 JPEG 编码前于内存中涂黑
- 内置 stdio MCP 服务器（9 个工具），支持连接 Claude Code/Cursor 等客户端

## 适用场景

- 用语音让 agent 帮我操作 Windows 应用和设置
- 希望桌面自动化数据不出本机，走本地模型
- 把桌面操作能力作为 MCP 工具接入 Claude Code/Cursor

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: ZeroDrag — Native Rust voice and screen desktop agent for Windows 11 and Linux
> L16:  Just one ~5.6 MB portable Rust binary with &lt;50 ms local execution , text-first UIA planning , mid-stream SSE ac
> L117: |**Local (Ollama · LM Studio · vLLM · OpenAI-Compatible)**|Loopback HTTP + idle-resetting `180s` auto timeout (con

## 星数曲线

```mermaid
xychart-beta
    title "GeekLuffy/ZeroDrag 星数(近 9 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 23 --> 65
    line [26, 38, 42, 44, 47, 55, 60, 62, 62]
```

2026-12-23 26 → 2027-01-02 62（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ee1640ffbca7` · [字段定义](../../DATASET.md)*
