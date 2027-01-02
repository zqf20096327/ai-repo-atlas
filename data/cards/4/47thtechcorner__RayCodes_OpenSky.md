# 47thtechcorner/RayCodes_OpenSky

⭐ 5 · HTML · 推送 2026-12-16 · [GitHub](https://github.com/47thtechcorner/RayCodes_OpenSky) · [官网](https://youtu.be/e_Aj5m0U0Y4) · 个人维护

**本地语音+多模型视觉的 Windows 桌面 AI Agent**

MIT 许可的桌面 AI Agent，支持 Windows/macOS/Linux。简单语音命令经本地 Whisper 处理，不唤醒视觉模型；屏幕视觉推理可在 Ollama（qwen3-vl:2b-instruct、gemma3:4b）、ChatGPT Codex、Gemini Live、OpenRouter 之间切换。提供 Windows x64 安装包，Gemini 路径需在 Google AI Studio 创建 API key，本地路径验证 Ollama 11434 端口。README 含三项生产测试工作流与测试提示词。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Whisper 语音旁路，简单命令约 309ms 不调用视觉模型
- 视觉推理可在 Ollama/ChatGPT Codex/Gemini Live/OpenRouter 间切换
- 支持气隙环境下的本地屏幕审计（Ollama 后端）
- 截图新鲜度检查监测突发警告与弹窗

## 适用场景

- 内网敏感仪表盘的本地化 UI 审计，不传截图上云
- 语音免手操作：滚动页面、切换窗口、启动应用
- 对比多个视觉模型在同一屏幕任务上的表现
- 实时监控健康看板并捕获突变告警

## 场景标签

`语音识别` `推理引擎` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: > **OpenSky** (`saadkamal/opensky`) is an MIT-licensed desktop AI agent for Windows, macOS, and Linux that executes
> L79: - 🛡️ **Air-Gapped UI Auditing:** Inspect internal dashboards and sensitive support screens through local Ollama wit
> L80: - ⚡ **Zero-Token Voice Navigation:** Scroll pages, switch windows, and launch apps in ~309 ms using local Whisper w

## 星数曲线

```mermaid
xychart-beta
    title "47thtechcorner/RayCodes_OpenSky 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-18 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5a66cf17dd17` · [字段定义](../../DATASET.md)*
