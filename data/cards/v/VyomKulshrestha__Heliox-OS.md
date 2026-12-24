# VyomKulshrestha/Heliox-OS

⭐ 70 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/VyomKulshrestha/Heliox-OS) · [官网](https://www.helioxos.dev/) · 个人维护

**跨平台开源桌面 agent：自然语言让 AI 替你操作电脑**

本地优先的桌面 agent，运行于 Windows、macOS 与 Linux 之上（非操作系统内核）。将文字或语音请求转为经验证的计划，经五级权限门与风险评分审查后才执行，支持事后撤销文件、剪贴板、环境变量等更改，并为执行过的任务提供可验证的签名回执。模型可自备 API key、使用订阅或经 Ollama/内置 llama.cpp 本地运行；语音识别与发声在本机完成。安装包未经签名/公证，首次安装需手动放行。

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

- 计划先行：每步带权限层级与风险评分，高危步骤需人工 Approve
- 三个审查者（对照模型、安全审查、可选本地 Gnomon 模型）可拦截计划
- 每步标注可否撤销，Undo 可恢复文件、剪贴板、环境变量、音量等
- 162 类动作，支持自有 key（OpenAI/Gemini/Claude/OpenRouter/Meta）或本地模型

## 适用场景

- 用打字或说话的方式让 AI 代为完成桌面、文件、Git、浏览器等操作
- 需要在执行不可逆操作前有人工审批和安全审查
- 希望语音识别与本地模型在本机运行、减少云端依赖

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L69: Heliox controls your computer with natural language, voice, and opt-in gestures: it plans supported work, applies p
> L71: Heliox OS is an MIT-licensed, local-first desktop agent for Windows, macOS, and Linux. It translates typed or spoke
> L24:  existing Codex or Claude subscription, or a local model through Ollama or the built-in llama.cpp runner. Speech

## 星数曲线

```mermaid
xychart-beta
    title "VyomKulshrestha/Heliox-OS 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-10", "2026-12-24"]
    y-axis "stars" 69 --> 72
    line [71, 70, 70]
```

2026-11-25 71 → 2026-12-24 70（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `f30fd98a81a0` · [字段定义](../../DATASET.md)*
