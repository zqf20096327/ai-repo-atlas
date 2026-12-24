# shubhamshnd/Open-Cluely

⭐ 220 · JavaScript · 推送 2026-12-07 · [GitHub](https://github.com/shubhamshnd/Open-Cluely) · [官网](https://github.com/shubhamshnd/Open-Cluely) · 个人维护

**面试与会议用的实时 AI 助手桌面应用：转录+截屏+生成回答**

Electron 桌面应用，将 AssemblyAI 流式转录、屏幕截图与 Gemini 生成组合在一个置顶小窗中。四个 AI 按钮（Ask AI / Screen AI / Suggest / Notes）分别发送不同上下文切片，产出完整答案、口头建议或结构化会议纪要；支持多 Gemini API key 故障切换、双路音频源转录、手机端聊天界面（端口 7823）。Windows 为主要目标平台，Linux 提供 .deb/AppImage；README 明确要求仅在允许录音与 AI 辅助的环境使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双路实时转录（系统/主机音频与麦克风），逐源开关与实时监听
- 四个 AI 按钮按场景发送不同上下文，输出含代码解答、口头建议与五段式会议纪要
- 多 Gemini API key 逗号分隔配置，配额/认证错误自动切换
- 内置 Web 服务器提供手机端聊天界面（端口 7823）

## 适用场景

- 技术面试中根据转录与屏幕内容获得解答与口头建议
- 会议中生成结构化纪要（要点、决定、行动项）
- 通过手机在同网络下与助手交互

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: Open-Cluely is an Electron desktop copilot for technical interviews and live meetings. It combines AssemblyAI stream
> L7: Open source alternative for Cluely and Parakeetai. Your Real-Time AI Interview Assistant 😉
> L16: - Dual-source live transcription for host/system audio and microphone input, with per-source toggles and a live mon

## 星数曲线

```mermaid
xychart-beta
    title "shubhamshnd/Open-Cluely 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 196 --> 222
    line [198, 203, 205, 206, 210, 211, 214, 215, 217, 219, 220, 220]
```

2026-11-25 198 → 2026-12-24 220（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `64c86aecaf5b` · [字段定义](../../DATASET.md)*
