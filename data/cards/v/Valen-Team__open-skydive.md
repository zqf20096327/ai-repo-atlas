# Valen-Team/open-skydive

⭐ 418 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Valen-Team/open-skydive) · [官网](https://valen-team.github.io/open-skydive/) · 组织维护 · 中文 README

**语音/文本操控真实桌面的开源 agent，带逐步审批控制**

Electron 桌面应用，用语音或文本指挥 AI 完成真实桌面上的操作：本地 Sherpa-ONNX 语音识别（支持英文和普通话）、OCR、蓝色虚拟指针标注目标，以及 Smart/Dual 等审批模式在关键步骤保留人工确认。可选接入 OpenAI、DeepSeek、Gemini、Claude、OpenRouter、Ollama/LM Studio 或自定义端点作为视觉模型；双校验器可复核点击位置与风险。提供 macOS/Windows/Linux 安装包、离线练习画布与 stdio MCP 服务器，供 Claude Code、Codex 等编码 agent 接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地语音识别包（134 MB Sherpa-ONNX）转录英文与普通话，麦克风音频不出设备
- Smart/Dual 审批模式：Dual 要求独立截图位置匹配与低风险判定，点击判定不授权打字
- 支持多云端与本地视觉模型接入（OpenAI/DeepSeek/Gemini/Claude/OpenRouter/Ollama/LM Studio/自定义端点）
- 零依赖 stdio MCP 服务器供 Claude Code、Codex、Cursor、OpenCode 连接

## 适用场景

- 用语音指挥桌面完成浏览器设置、表单填写等操作，关键步骤人工确认
- 无 API key 情况下在离线练习画布中体验桌面控制流程
- 让 Claude Code/Codex 等编码 agent 通过 MCP 读取桌面状态并执行动作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9:  Steer your real desktop by voice or text, with human control at every critical step. Local speech recognition, blue
> L23: 3. **Review the target.** In **Smart** mode, verified low-risk steps can run automatically. In **Dual**, automatic 
> L70: |**OpenAI**|v0.6.2 & source|`OPENAI_API_KEY` (`gpt-6.1-terra` default)|Screenshots, commands, transcript fragments 

## 星数曲线

```mermaid
xychart-beta
    title "Valen-Team/open-skydive 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 59 --> 450
    line [91, 273, 370, 418]
```

2026-12-17 91 → 2026-12-20 418（+327）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b42d572a447d` · [字段定义](../../DATASET.md)*
