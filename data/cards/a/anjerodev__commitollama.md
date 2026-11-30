# anjerodev/commitollama

⭐ 99 · TypeScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/anjerodev/commitollama) · [官网](https://marketplace.visualstudio.com/items?itemName=commitollama.commitollama) · 个人维护

**VS Code 扩展：用本地 Ollama 生成 Git 提交信息**

运行在 VS Code 中的提交信息生成扩展，读取暂存的 Git diff 并调用本地推理服务生成提交信息，写入提交输入框。默认后端为本地 Ollama（127.0.0.1:11434），也可切换到 OpenAI 兼容服务（如 LM Studio 的 1234 端口）或 Ollama Cloud。提供模型快速切换、三种 diff 处理策略（auto/diff/summaries）、提交模板与 emoji/语言/温度等配置项，以及后台预生成文件摘要以加快提交。无 API key、无遥测、可离线使用。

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

- 基于本地 Ollama 生成提交信息，无需 API key、可离线运行
- 支持 OpenAI 兼容服务（LM Studio 等）与 Ollama Cloud 端点切换
- 后台预生成变更摘要，提交时复用缓存以加快生成
- 提供提交模板、语言、emoji、温度与自定义 prompt 等配置项

## 适用场景

- 在 VS Code 中为暂存的改动自动生成提交信息草稿
- 离线或无遥测环境下生成 commit message
- 搭配本地小模型（如 Qwen2.5-Coder 3B）快速生成提交信息

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: A free alternative to Github Copilot's commit generator that runs on your device using [Ollama][1].
> L20: - Install [Ollama][1] on your local machine.
> L41: 4. The generated commit message is written to the commit input box.

## 星数曲线

```mermaid
xychart-beta
    title "anjerodev/commitollama 星数(近 2 点)"
    x-axis ["2026-10-28", "2026-11-30"]
    y-axis "stars" 98 --> 100
    line [99, 99]
```

2026-10-28 99 → 2026-11-30 99（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `66c4632d7229` · [字段定义](../../DATASET.md)*
