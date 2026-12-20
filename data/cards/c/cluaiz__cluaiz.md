# cluaiz/cluaiz

⭐ 38 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/cluaiz/cluaiz) · [官网](https://cluaiz.com) · 组织维护

**本地 AI 推理引擎：多模态、代理与工具经统一 API 交付**

用 Rust 编写的本地 AI 引擎：聊天、视觉、语音合成/转录与嵌入共享一个进程、一个模型库和一个 OpenAI 兼容 API。每次加载模型前测量空闲 GPU 显存与 RAM，自动决定层放置、上下文与 KV cache；MoE 专家在内存不足时可从 SSD 流式读取。代理可读写文件并执行命令，默认沙箱、变更前询问并记录审计日志；技能、插件与 MCP 服务器提供扩展，数据可存于文件、SQLite、Postgres、MySQL 或 MongoDB。通过安装脚本分发，支持 Windows/Linux/macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次加载前测量 GPU/RAM 并自动规划模型放置，`cluaiz show` 打印决策依据
- 聊天、视觉、语音、转录与嵌入共用一个进程、模型库与 OpenAI 兼容 API
- MoE 模型超过 VRAM+RAM 时从 SSD 流式运行（含专家预取与缓存）
- 代理默认沙箱运行、变更前询问、全操作写入审计日志

## 适用场景

- 在没有独立 GPU 或显存有限的机器上运行大模型
- 用一个服务同时给应用提供聊天、语音与嵌入接口
- 让代理在文件夹内读写文件、执行命令并保留审计记录
- 接入 Claude Desktop、Cursor 等 MCP 客户端

## 场景标签

`推理引擎` `多模态` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L20: Models that think, see, listen, speak and remember, behind one OpenAI-compatible API, on your machine
> L25: Agents read, edit and run commands, and ask before they touch. Skills, plugins and MCP servers teach it something
> L66: |**Your existing apps**|OpenAI-compatible routes, plus CEP (JSON-RPC 2.0) over HTTP, MCP or a C library for everyth
> L134: Under the hood, GGUF models run on llama.cpp and speech and vision models on

## 星数曲线

```mermaid
xychart-beta
    title "cluaiz/cluaiz 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-20"]
    y-axis "stars" 30 --> 39
    line [31, 32, 33, 34, 33, 34, 35, 36, 37, 38, 38]
```

2026-11-21 31 → 2026-12-20 38（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e19643f41264` · [字段定义](../../DATASET.md)*
