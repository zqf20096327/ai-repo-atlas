# fortalbrz/ollama2cpp

⭐ 3 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/fortalbrz/ollama2cpp) · 个人维护

**复用 Ollama 已下载模型，配置并启动 llama.cpp 服务器**

一个 Python 命令行工具，读取 Ollama 的模型目录中的 GGUF 文件，以其为只读来源启动 llama.cpp 的 llama-server，并提供 OpenAI 兼容接口。首运行自动定位模型目录、按显存选择模型并生成配置；optimize 子命令通过 llama-bench 基准测试搜索最快推理参数（GPU 层卸载、flash attention、线程数、batch 大小）并按模型与上下文保存 profile。需要 Python 3.12+、uv、Ollama 与 llama.cpp；Ollama 目录只读，不复制或修改其中文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 Ollama 模型库中的 GGUF 文件，无需下载或转换
- 基于 llama-bench 的基准测试自动寻找最快 llama-server 设置并保存 profile
- 提供 OpenAI 兼容服务器（默认 http://127.0.0.1:8080）
- list/info/doctor/free 等 10 个子命令覆盖模型查看、诊断与显存释放

## 适用场景

- 用 Ollama 已拉取的模型启动 llama.cpp 服务器
- 为本地 GPU 自动寻找推理速度最快的运行参数
- 在 Ollama 与 llama.cpp 间切换而不重复下载模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Start `llama-server` (llama.cpp) on the GGUF files of the models you already pulled with Ollama.
> L5: Ollama is convenient, but llama.cpp usually generates tokens faster once its settings fit your GPU
> L69: |`serve` (default)|Start llama-server on a model. Extra llama-server arguments go after `--`.|`-m/--model`, `--olla

## 星数曲线

```mermaid
xychart-beta
    title "fortalbrz/ollama2cpp 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `673b953a59cf` · [字段定义](../../DATASET.md)*
