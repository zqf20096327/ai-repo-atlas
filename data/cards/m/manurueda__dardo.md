# manurueda/dardo

⭐ 172 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/manurueda/dardo) · [官网](https://heydardo.com) · 个人维护

**用语音指挥 Mac 操作的开源屏幕与语音代理**

运行于 Apple silicon Mac 的开源桌面代理：用户以语音下达指令，本机语音模型把语音转成文本，代理读取屏幕、移动指针、点击和输入，并检查操作是否完成。思考能力复用用户已有的 Claude 或 ChatGPT 订阅（通过 Claude Code / Codex CLI），也可用 API key 或本地模型。应用约 32 MB，自动更新，提供历史记录、任务列表、快捷词、后台操作开关等功能。需要 macOS 14+、Apple silicon；语音模型约 481 MB 会在首次使用时下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本机语音转写（Cohere Transcribe Nano，14 种语言），可配置 Parakeet（25 种语言）
- 复用 Claude/ChatGPT 订阅驱动，无需另付 API 费用；也支持 ollama/lmstudio/vllm/openai-compatible 本地模型
- 查看屏幕、点击、输入并验证执行结果；支持长任务分步列表与失败报告
- 自定义快捷词与词汇学习（"learn Supabase"）

## 适用场景

- 动口不动手地让 Mac 回邮件、切标签页、截图
- 把口头长请求拆成清单逐步完成
- 用自己的订阅计划驱动桌面自动化代理

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Dardo is an open-source agent for your computer that you talk to. It hears you
> L8: with a speech model on your own Mac, and it thinks with the Claude or ChatGPT
> L181: There is nothing to choose. Claude Code with Sonnet 5.6 thinks and talks with

## 星数曲线

```mermaid
xychart-beta
    title "manurueda/dardo 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 18 --> 186
    line [32, 158, 172]
```

2026-12-24 32 → 2026-12-26 172（+140）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9f3a2ed71a09` · [字段定义](../../DATASET.md)*
