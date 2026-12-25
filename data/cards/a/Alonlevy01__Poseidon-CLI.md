# Alonlevy01/Poseidon-CLI

⭐ 4 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Alonlevy01/Poseidon-CLI) · 个人维护

**本地优先的 AI 编码引擎，提供 Windows 桌面、Web 与 CLI 三种界面**

单一编码引擎的三个界面：Tauri v2 原生 Windows 桌面应用、Web 工作台与终端 CLI。核心机制包括：本地推理引擎（MyQwenEngine Qwen4-35B-A3B）零 API key 运行、思考力度流式控制、BM25+稠密 RRF 混合检索、零 LLM 的 AST 调用图、可选的编辑后代码审查、原子 diff 与 --network none 的 Docker 测试沙箱。MCP 客户端支持 stdio/HTTP/SSE 三种传输。需 Python 3.12+ 与 uv；Windows 桌面从源码构建需 Node.js、Rust 与 WebView2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地推理（MyQwenEngine Qwen4）可零 API key 运行
- 混合 BM25 + FastEmbed ONNX 稠密向量检索与零 LLM AST 调用图
- MCP 客户端支持 stdio、HTTP、SSE 传输
- 不可信代码运行在 --network none、cap_drop ALL 的 Docker 沙箱

## 适用场景

- 在本地离线环境下用 AI 代理读写和修改代码
- 通过 CLI 无头模式在 CI 管道中运行编码代理
- 在隔离沙箱中运行项目测试并回滚编辑快照

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  One AI coding engine — three native surfaces: Windows Desktop App, Web Workbench, and Terminal CLI.
> L21:  Built for precision hard-surface coding workflows with zero overhead on local inference engines (such as <code>MyQ
> L60:  - Streams live collapsible **Thought process** blocks natively from **`MyQwenEngine`** (`reasoning_effort` + `delt

## 星数曲线

```mermaid
xychart-beta
    title "Alonlevy01/Poseidon-CLI 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-25"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-19 4 → 2026-12-25 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `1e9b813e634f` · [字段定义](../../DATASET.md)*
