# KiidxAtlas/dial

⭐ 26 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/KiidxAtlas/dial) · [官网](https://dial.rootatlas.dev/) · 个人维护

**可审查可回滚编辑的终端编程 Agent**

Rust 编写的开源终端编程 Agent，对每次编辑建立检查点，在报告完成前运行相关测试并展示命令与结果作为证据，支持 /review files 按文件保留或回滚编辑、/undo 恢复检查点。模型方面支持 Apple Silicon 上的 MLX、经 llama.cpp 的 GGUF、LM Studio、Ollama、OpenAI 兼容端点及托管 API。提供 ask/write/readonly/auto/yolo 审批模式、可选 OS 沙箱，安装器在 macOS 和图形化 Linux 上附带 Dial Desktop 桌面应用，MIT 许可。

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

- 每次编辑建立检查点，完成前展示测试证据，失败测试可注册为复现用例
- /review files 与 /undo files 支持按文件审查、保留或回滚，重启后仍可回滚
- 支持全本地模型：MLX、GGUF（llama.cpp）、LM Studio、Ollama 及 OpenAI 兼容端点
- 可选 OS 沙箱（sandbox-exec/bubblewrap/AppContainer）与 git 保护命令拦截

## 适用场景

- 让 AI 修 bug 时逐文件审查并回滚不满意的改动
- 要求 Agent 在声明完成前出示测试运行证据
- 在本地机器上用 Ollama/LM Studio 等本地模型跑编程 Agent
- 通过 RPC/ACP 从编辑器或脚本驱动 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: ### The coding agent that proves its work.
> L34: |**🧠 Any model, including fully local**|MLX on Apple Silicon, GGUF through llama.cpp, LM Studio, Ollama, any OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "KiidxAtlas/dial 星数(近 5 点)"
    x-axis ["2026-11-14", "2026-12-10", "2026-12-12", "2026-12-16", "2027-01-02"]
    y-axis "stars" 1 --> 27
    line [3, 20, 24, 25, 25]
```

2026-11-14 3 → 2027-01-02 25（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a4400765305c` · [字段定义](../../DATASET.md)*
