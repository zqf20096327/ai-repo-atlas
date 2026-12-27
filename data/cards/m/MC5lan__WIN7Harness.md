# MC5lan/WIN7Harness

⭐ 20 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/MC5lan/WIN7Harness) · [官网](https://mc5lan.github.io/) · 个人维护 · 中文 README

**给 Win7 SP1 用户提供本地 AI 编程智能体**

以 Go 1.20.14 静态编译的单一核心承载 Agent、工具与会话，界面用随包分发的 WebView2 Fixed 109，无需 .NET、Electron 或系统 Evergreen 运行时，专为 Windows 7 SP1 x64（及 Win10/11）提供 32/64 位安装包与约 5 MB 的小分发包（自动识别架构、镜像下载并校验 SHA-256）。接入 OpenAI 兼容端点与 Anthropic、Gemini 协议，提供文件读写、命令执行、Git、LSP、MCP、子代理等编程工具，以及桌面/浏览器控制、会话记忆、签名插件市场与 Vosk 语音插件。README 提示 Win7 与 Go 1.20 已停止上游安全更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Go 静态核心 + 随包 WebView2 Fixed 109，无系统运行时依赖
- 编程智能体：文件读写、命令执行、Git、LSP、MCP、子代理与并行任务
- OpenAI/Anthropic/Gemini 多协议，流式、工具调用与自动降级
- 签名插件市场、WASM 沙箱与 Ed25519 验签的自动更新

## 适用场景

- 在无法升级系统的 Windows 7 老机器上运行 AI 编程助手
- 填写本地 Ollama 端点在局域网内离线使用编程智能体
- 通过手机远程指挥台下达多会话编程指令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: WIN7 Harness 把现代 AI 编程智能体带到 **Windows 7 SP1**。单一 Go 静态核心承载 Agent、工具与会话，界面使用随包分发的 WebView2 Fixed 109，无需安装系统 Evergree
> L60: - **编程智能体** — 文件读写与搜索、命令执行、测试、Git、LSP、代码索引、补丁审阅、MCP、子代理、技能包、并行任务与后台目标循环。

## 星数曲线

```mermaid
xychart-beta
    title "MC5lan/WIN7Harness 星数(近 12 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4 --> 21
    line [5, 7, 8, 9, 10, 12, 14, 15, 16, 19, 20, 20]
```

2026-11-30 5 → 2026-12-27 20（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `3bd8827c8a83` · [字段定义](../../DATASET.md)*
