# moooff/HermitUI

⭐ 21 · HTML · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/moooff/HermitUI) · 个人维护

**单 HTML 文件的本地私密 AI 聊天界面，浏览器内跑模型**

一个 .html 文件形式的聊天界面，打开即运行、无安装、不落盘存储（无 localStorage/cookie/遥测），关闭标签页即清除。提供五个单文件应用：连接自有模型服务器的聊天端、内置 wllama（llama.cpp 编译为 WebAssembly）在浏览器内直接跑 GGUF 模型的版本、在标签页内用 Pyodide 写并运行 Python 的 Agent、运行于 WebAssembly Linux（unkernel）中的 Agent v2 原型，以及清洗 AI 文本的 Cleaner。面向气隙电脑、受限公司网络等无法安装软件的环境；Agent 的沙箱靠 denylist 阻断网络，作者提示并非完备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单 HTML 文件运行，无安装、无存储、无遥测
- wllama（WebAssembly 版 llama.cpp）在浏览器内跑 GGUF 模型，支持 WebGPU
- 兼容任意 OpenAI chat completions API 服务器（LM Studio/Ollama/llama.cpp/vLLM 等）
- Agent 在标签页内写并运行 Python，每步需人工批准、可撤销

## 适用场景

- 在气隙或受限内网电脑上与本地模型聊天
- 手机/平板通过局域网访问另一台机器上的模型
- 让 Agent 在浏览器内沙箱里处理 CSV、画图等任务
- 清洗其他模型生成的文本中的隐藏字符与排版

## 场景标签

`聊天机器人` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: HermitUI is a chat interface that comes as one `.html` file. There is nothing to install: open the file and it runs
> L55: The in-browser build runs GGUF models with wllama, which is llama.cpp compiled to WebAssembly, with WebGPU when the
> L135: Give HermitUI Agent a task, like *"clean up these CSVs and chart the monthly totals"*. It writes Python and runs i

## 星数曲线

```mermaid
xychart-beta
    title "moooff/HermitUI 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-28", "2026-12-31"]
    y-axis "stars" 15 --> 22
    line [16, 18, 19, 20, 21, 21]
```

2026-12-01 16 → 2026-12-31 21（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `26eefe7de1c7` · [字段定义](../../DATASET.md)*
