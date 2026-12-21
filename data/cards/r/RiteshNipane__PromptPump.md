# RiteshNipane/PromptPump

⭐ 5 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/RiteshNipane/PromptPump) · 个人维护

**开发者的本地提示词增强工具：一行想法扩展为结构化编码提示词**

通过 pipx/pip 安装的 CLI 工具，读取用户的一行指令与本地项目工作区（文件树、函数签名），调用本地 Ollama 模型编译出含角色、目标、约束、输出格式的结构化提示词，并复制到剪贴板。提供 code/image/content 三种提示词类型、内置 stack 规则、BM25 上下文打包、可选的意图分类步骤（默认关闭），以及 doctor/telemetry 等诊断命令。全程本地运行、无需 API key；README 声明其不保证输出质量，最终结果仍取决于执行提示词的模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地扫描代码库生成带文件树与函数签名的代码提示词
- 支持 code/image/content 三种提示词类型与可复用 stack 规则
- 可选 Ollama 意图分类步骤，带 0.85/0.60 阈值的 smart 模式
- telemetry 命令测量 TTFT、tokens/sec 与峰值 GPU 内存

## 适用场景

- 把'给 API 加 JWT 认证'这类短指令扩写成可直接使用的编码提示词
- 为图像生成模型补全主题、风格、构图与光照描述
- 在无网络、无 API key 的环境里优化提示词

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L11: 100% local · no API keys · prompts stay on your machine
> L29: PromptPump compiles these prompts locally with Ollama and can copy the enhanced prompt to your clipboard.
> L123: if installed); PromptPump enhances prompts and does not generate the final image or story itself.

## 星数曲线

```mermaid
xychart-beta
    title "RiteshNipane/PromptPump 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-19", "2026-12-21"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-03 3 → 2026-12-21 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d3bba6badcf1` · [字段定义](../../DATASET.md)*
