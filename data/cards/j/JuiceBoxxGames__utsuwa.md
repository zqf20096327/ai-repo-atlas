# JuiceBoxxGames/utsuwa

⭐ 173 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/JuiceBoxxGames/utsuwa) · [官网](https://www.utsuwa.ai) · 组织维护

**开源 AI 虚拟伴侣平台：3D 头像+聊天+养成系统**

以 3D VRM 头像为载体的 AI 伴侣应用：加载 VRM 模型进行聊天、语音输入/TTS 与口型同步，跟踪情绪并支持触摸反应、AR 模式、拍照模式等展示机制；配以约会模拟式关系养成系统（好感/信任等多轴、8 个关系阶段、视觉小说事件）。数据用 IndexedDB 本地存储，不出设备；支持全本地运行栈（本地 LLM/STT/TTS）。提供浏览器版与 Tauri 桌面版（含透明悬浮 Overlay），自述为 Grok Companion 的开源替代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3D VRM 头像：AR 模式、拍照模式、触摸反应与情绪表情
- 支持 8 家 LLM 供应商与 MCP 工具接入
- 约会模拟式关系系统：多轴关系追踪、8 个阶段、视觉小说事件
- 本地优先：IndexedDB 存储 + Ollama/LM Studio/本地 Whisper/本地 TTS 全离线方案

## 适用场景

- 拥有一个可对话、有记忆、随互动成长的 3D 虚拟伴侣
- 在支持 WebXR 的设备上把伴侣放到真实房间中互动
- 完全离线/隐私场景下运行整个 AI 伴侣栈
- 给伴侣设定自定义名字、性格与系统提示词

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L41: **Utsuwa is an open-source AI companion with 3D VRM avatars.** A platform where you can have a virtual companion th
> L66: - **LLM Integration**: Support for 8 LLM providers: OpenAI, Anthropic, Google, xAI, DeepSeek, Ollama, LM Studio, an
> L97: - **Multi-axis Relationships**: Track affection, trust, intimacy, comfort, and respect separately

## 星数曲线

```mermaid
xychart-beta
    title "JuiceBoxxGames/utsuwa 星数(近 17 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 151 --> 175
    line [153, 154, 156, 157, 158, 160, 161, 162, 164, 166, 167, 168, 169, 171, 172, 173, 173]
```

2026-11-21 153 → 2026-12-20 173（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d1fce520c2bf` · [字段定义](../../DATASET.md)*
