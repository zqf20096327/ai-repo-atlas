# sepandhaghighi/mytext

⭐ 25 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/sepandhaghighi/mytext) · 个人维护 · 中文 README

**给终端用户的 LLM 文本改写 CLI 与 Python 库**

MyText 是一个通过 LLM 提供商 API 对输入文本做改写、释义与语气调整的命令行工具和 Python 库。提供 8 种处理模式（润色、释义、语法、摘要、简化、列表化、缩短、表情化）和 12 种语气选项，支持按环境变量自动检测并选择第一个可用的提供商，也可用 --provider/--model 参数指定。配置优先级为 CLI 参数 > 环境变量 > 内置默认值。文本处理需调用云端 API，需具备相应 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 种文本处理模式与 12 种语气选项，可组合使用
- 支持 6 个 LLM 提供商，按环境变量自动选择可用项
- 提供单次运行与交互循环两种 CLI 用法
- 同时提供 CLI 与 Python API（run_mytext 函数）

## 适用场景

- 把草稿文本改成正式/学术等指定语气
- 对文本做语法纠正或摘要简化
- 在终端以循环模式连续处理多段文本

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9:  MyText is a lightweight AI-powered text enhancement tool that rewrites, paraphrases, and adjusts tone using modern 
> L75: > Supported modes: `polish`, `paraphrase`, `grammar`, `summarize`, `simplify`, `bulletize`, `shorten`, `emojify`
> L81: > Supported providers: `auto`, `ai-studio`, `cloudflare`, `openrouter`, `cerebras`, `groq`, `nvidia`

## 星数曲线

```mermaid
xychart-beta
    title "sepandhaghighi/mytext 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-15", "2026-12-25"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-11-26 23 → 2026-12-25 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0daa31b4e60b` · [字段定义](../../DATASET.md)*
