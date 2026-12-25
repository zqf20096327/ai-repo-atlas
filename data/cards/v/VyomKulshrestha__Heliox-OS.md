# VyomKulshrestha/Heliox-OS

⭐ 70 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/VyomKulshrestha/Heliox-OS) · [官网](https://www.helioxos.dev/) · 个人维护

**自然语言控制桌面操作的开源 agent，带计划审批与撤销**

本地优先的桌面 agent，将文字或语音请求转为经过校验的执行计划：每步标注权限层级与风险分，风险步骤需用户批准；内置三类审查者（复核模型、安全审查者、可选本地模型 Gnomon）可拦截计划但不可移除批准。执行后支持按任务撤销文件、剪贴板、环境变量等改动，并为已执行任务生成可验证的签名回执。支持自有 API key、订阅登录或经 Ollama/内置 llama.cpp 的本地模型，语音识别与合成在本机运行。提供 Windows/macOS/Linux 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 计划先行：权限层级、风险评分与三重审查者机制
- 每步标注 Can undo/Can't undo，支持按任务撤销改动
- 签名任务回执，可用一条命令验证
- 162 种动作类型，21 个可执行 specialist，支持文本/语音/手势/注视等多通道输入

## 适用场景

- 用对话或语音让 agent 代为执行文件、浏览器、Git 等桌面操作
- 对有风险或不可逆的系统操作要求先审批、后执行、可撤销
- 在本地模型/本地语音下使用桌面自动化

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L70: Heliox OS is an MIT-licensed, local-first desktop agent for Windows, macOS, and Linux. It translates typed or spoke
> L68: Heliox controls your computer with natural language, voice, and opt-in gestures: it plans supported work, applies p

## 星数曲线

```mermaid
xychart-beta
    title "VyomKulshrestha/Heliox-OS 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-25"]
    y-axis "stars" 69 --> 72
    line [71, 70, 70]
```

2026-11-26 71 → 2026-12-25 70（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `c3b1187dbc55` · [字段定义](../../DATASET.md)*
