# sogoodayo/MiniSkydive-DeepSeek

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/sogoodayo/MiniSkydive-DeepSeek) · 个人维护 · 中文 README

**面向桌面用户的语音驱动 computer-use 智能体（DeepSeek API fork）**

MiG-NJU/MiniSkydive 的非官方 fork，在原项目基础上加入 DeepSeek 官方 API（dialect: deepseek）与英文/简体中文界面切换。本体为开源桌面 agent：持续监听语音与屏幕变化，实时流式执行 GUI 操作，支持即时执行与深度规划两种模式，按时间范围回忆屏幕内容（Computer Memory）。通过任意 OpenAI 兼容 HTTP 视觉 LLM、OpenAI Realtime 或 Gemini Live WebSocket API 接入模型，内置 SenseVoice-Small int8 端侧流式 ASR。提供 macOS/Windows/Linux 安装包、Android APK 与 MCP/Skill 插件，fork 修改需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 新增 DeepSeek 官方 API 支持（dialect: deepseek）与中英文界面切换
- 实时流式执行：边说边行动，屏幕更新自动响应，可随时打断
- 接入任意 OpenAI 兼容视觉 LLM、OpenAI Realtime、Gemini Live WebSocket API
- 内置 SenseVoice-Small int8 端侧流式 ASR，无需 ASR API key

## 适用场景

- 用语音指挥 agent 操作电脑上的 GUI 应用
- 边讲解边让 agent 执行并核验任务是否成功
- 通过 MCP/Skill 将桌面 agent 接入其他工具链

## 场景标签

`GUI 自动化` `语音识别` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L2:  You Speak, I Act — An open-source Skydive style desktop agent
> L37: Bring **any OpenAI-compatible HTTP Vision LLM**, **OpenAI Realtime WebSocket API**, or **Google Gemini Live WebSock

## 星数曲线

```mermaid
xychart-beta
    title "sogoodayo/MiniSkydive-DeepSeek 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a1da82b80ef9` · [字段定义](../../DATASET.md)*
