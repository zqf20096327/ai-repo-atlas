# ibra-Tuna/Slate

⭐ 3 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ibra-Tuna/Slate) · [官网](https://ibra-tuna.github.io/Slate/) · 个人维护

**Windows 本地优先 AI 编码 agent，编辑/命令先征得同意**

基于 Rust/Tauri 的 Windows 桌面 AI 编码工作区（MIT，v0.5.4 Beta），连接用户自有的 Ollama 模型运行 agent：读取/编辑文件、执行命令均在批准卡片确认后进行，提供内联 diff、逐块回滚与检查点恢复。集成模型管理器、GPU 运行遥测、Parakeet/Chatterbox ONNX 本地语音、文件树、grep、内置终端与命令面板。云模型为可选且仅限聊天；模型需用户自行导入 GGUF，Slate 不代下载。安装器未签名，SmartScreen 可能告警。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 审批制 agent：文件编辑与 shell 命令先展示提议内容再批准执行
- 本地语音：Parakeet Ultra 转写与 Chatterbox Nano v2 合成，经 ONNX Runtime DirectML 运行
- 统一本地模型 slate-unified（多模态）+ slate-router 门控，由用户 GGUF 导入
- GPU 遥测显示模型落在显存/内存/CPU，支持 12 主题与命令面板

## 适用场景

- 在 Windows 上用本地模型对项目文件做可审查的 agent 式修改
- 不联网（或仅聊天联网）环境下的本地 LLM 编码助手
- 给聊天/工具调用/视觉等角色分别指派不同本地模型

## 场景标签

`编码 Agent` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L1: Slate — a local-first AI coding workspace
> L6:  Chat with your own models and let an agent work in your project. Slate asks before it edits
> L65: |**Optional cloud models**|OpenAI, Anthropic, OpenRouter, Groq, or any OpenAI-compatible endpoint. Your key stays i

## 星数曲线

```mermaid
xychart-beta
    title "ibra-Tuna/Slate 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5998e2438453` · [字段定义](../../DATASET.md)*
