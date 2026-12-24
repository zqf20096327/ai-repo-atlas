# VyomKulshrestha/Heliox-OS

⭐ 70 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/VyomKulshrestha/Heliox-OS) · [官网](https://www.helioxos.dev/) · 个人维护

**本地优先的桌面 AI 代理：听你说并代你操作电脑**

MIT 许可的本地优先桌面代理，覆盖 Windows、macOS、Linux。将键入或语音请求翻译为带权限层级与风险评分的执行计划，经三个审查器检查后通过专家提供者路由执行，并对变更动作做独立后置校验。支持 162 种动作类型、逐步撤销、签名任务回执、语音/手势/注视等多输入通道。模型可用 OpenAI/Gemini/Claude/OpenRouter/Meta 密钥、Codex 或 Claude 订阅，或经 Ollama/内置 llama.cpp 运行本地模型；语音识别与合成在本机运行。安装包未做代码签名/公证，首次运行需手动放行。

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

- 计划先于执行：每步含权限层级与风险评分，危险步骤需人工批准
- 三个审查器（第二模型核对、安全审查、可选本地 Gnomon 模型）可拦截计划
- 每步标注可否撤销，任务级撤销可恢复文件、剪贴板、环境变量等
- 162 种动作类型，其中 85 项变更动作有独立后置校验

## 适用场景

- 用自然语言或语音让代理替我完成浏览器、文件、进程等桌面操作
- 高风险或不可逆操作前强制人工审批并保留可回退路径
- 在本机离线运行模型与语音，控制数据外发范围
- 任务执行后核验签名回执，留存审计证据

## 场景标签

`GUI 自动化` `多模态` · 领域:效率与自动化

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `aaf922dc9fd6` · [字段定义](../../DATASET.md)*
