# KiidxAtlas/dial

⭐ 25 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/KiidxAtlas/dial) · [官网](https://dial.rootatlas.dev/) · 个人维护

**终端编码 agent：每次编辑可撤销，先跑测试再报完成**

Rust 编写的终端编码 agent，对每次编辑建立检查点，支持 /review files 逐文件审阅与 /undo 恢复，在报告完成前运行相关测试并展示命令与结果，可将失败测试注册为复现用例。支持 macOS/Linux/WSL2 的可选 OS 沙箱（sandbox-exec/bubblewrap/AppContainer）与 git 保护。模型可接入本地（MLX、GGUF、LM Studio、Ollama）或托管端点，Apple Silicon 上可从会话训练 LoRA 适配器。通过安装脚本部署，另有 Dial Desktop 图形界面与编辑器 RPC/ACP 集成。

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

- 每次编辑检查点化，/review files 与 /undo 支持逐文件恢复
- 报告完成前运行测试并展示证据，失败测试可注册为复现用例
- 支持 MLX、GGUF（llama.cpp）、LM Studio、Ollama 及 OpenAI 兼容端点
- macOS/Linux/WSL2 可选 OS 沙箱与 git 危险命令防护

## 适用场景

- 在终端里让 agent 修复失败测试并核验改动
- 使用本地模型进行代码编辑，配合沙箱限制命令执行
- 逐文件审阅并选择性撤销 agent 的修改

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: ### The coding agent that proves its work.
> L31: |**🧪 Evidence, not "done"**|After making changes, Dial runs the relevant tests and shows you the commands and resul
> L34: |**🧠 Any model, including fully local**|MLX on Apple Silicon, GGUF through llama.cpp, LM Studio, Ollama, any OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "KiidxAtlas/dial 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-26"]
    y-axis "stars" 1 --> 27
    line [3, 20, 24, 25, 25]
```

2026-11-02 3 → 2026-12-26 25（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `93b19f669f86` · [字段定义](../../DATASET.md)*
