# KiidxAtlas/dial

⭐ 25 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/KiidxAtlas/dial) · [官网](https://dial.rootatlas.dev/) · 个人维护

**终端沙箱编码 agent：每次编辑可撤销，完成前先跑测试**

基于 Rust 的终端编码 agent：对每次编辑建立检查点，报告完成前先运行测试并展示命令与结果，失败测试可注册为复现用例（修复前须失败、修复后须通过）。提供 /review 与 /undo 按文件保留或回滚编辑，支持 macOS/Linux/WSL2 的 OS 级沙箱（sandbox-exec/bubblewrap/AppContainer）与 git 保护。模型可接入本地（MLX、llama.cpp GGUF、LM Studio、Ollama）或托管 API。安装器同时提供 Dial Desktop 桌面应用，支持 RPC/ACP 编辑器集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次编辑建立检查点，可用 /review /undo 逐文件保留或回滚
- 完成前运行相关测试并展示命令与结果作为证据
- 支持 MLX、llama.cpp、LM Studio、Ollama 等本地模型及 OpenAI 兼容端点
- Apple Silicon 上可从会话训练 LoRA 适配器并通过保留集检查筛选

## 适用场景

- 让 agent 修复失败测试并要求先跑测试作为证据
- 对 agent 的每次编辑逐文件审查后选择保留或撤销
- 无 API key 环境下用本地模型运行编码 agent

## 场景标签

`编码 Agent` `微调` · 领域:编码与开发

## 证据(README 行号)

> L33: |**🧠 Any model, including fully local**|MLX on Apple Silicon, GGUF through llama.cpp, LM Studio, Ollama, any OpenAI
> L65: |macOS 13+, Linux (x86-64/arm64), WSL2|`curl -fsSL https://dial.rootatlas.dev/install \|sh`|

## 星数曲线

```mermaid
xychart-beta
    title "KiidxAtlas/dial 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1 --> 27
    line [3, 20, 24, 25, 25]
```

2026-11-02 3 → 2026-12-17 25（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `12dd59d6d80e` · [字段定义](../../DATASET.md)*
