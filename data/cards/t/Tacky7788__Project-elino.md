# Tacky7788/Project-elino

⭐ 10 · TypeScript · MIT · 推送 2026-03-23 · [GitHub](https://github.com/Tacky7788/Project-elino) · 个人维护 · 中文 README

**桌面 Live2D/VRM AI 陪伴应用：带长期记忆与语音对话**

基于 Electron 的 Windows 桌面 AI 伴侣应用，渲染 Live2D 与 VRM 角色并接入用户选择的 LLM。四层记忆架构（事实/摘要/关系/情绪状态）采用 BM25+向量混合检索与 RRF 融合，带遗忘曲线与情绪权重；支持 Whisper STT、OpenAI TTS/VOICEVOX 语音对话、口型同步、主动搭话、多角色槽位。数据存本地目录，无云端与遥测。仅支持 Windows，Live2D SDK 需单独下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四层记忆架构，BM25+向量并行检索经 RRF 融合
- 遗忘曲线保留分数与 6 轴情绪状态跨会话持久化
- Whisper STT + OpenAI TTS/VOICEVOX/浏览器 TTS 语音对话
- Live2D 与 VRM 双格式支持，切换时记忆与性格保留

## 适用场景

- 桌面养一个能记住我偏好的 AI 陪伴角色
- 为 Live2D/VRM 形象配置语音对话和性格
- 用 YouTube 直播聊天流让角色与观众互动（WIP）
- 通过 OSC 让角色在 VRChat 里对话（WIP）

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L13: ELINO is an AI companion that lives on your desktop — not in a browser tab.
> L15: It renders Live2D/VRM characters, connects to the LLM of your choice, and remembers you. Not just your last message
> L107: ## Supported LLMs

## 星数曲线

```mermaid
xychart-beta
    title "Tacky7788/Project-elino 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `49156bf61ca1` · [字段定义](../../DATASET.md)*
