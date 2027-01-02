# SakethKanchi/parley

⭐ 40 · Rust · ISC · 推送 2026-12-30 · [GitHub](https://github.com/SakethKanchi/parley) · [官网](https://sakethkanchi.github.io/parley-landing/) · 个人维护

**自托管 Discord 机器人：录制语音会议并按说话人转写生成 AI 笔记**

以 Discord 机器人形式接入语音频道，利用 Discord 为每位说话人提供的独立音频流实现按人分轨转写，会议结束后在主题串中发布摘要、议题、决定、待办事项与开放问题。提供 Web 面板（会议列表、检索、按人过滤的行动项、发言时长统计），支持自动加入/离开、可搜索归档、自定义斜杠命令与签名 Webhook。本地转写基于 faster-whisper 等 sidecar 引擎，笔记生成可用本地 Ollama 或云服务商。提供桌面应用、Docker 与裸机三种部署方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每位说话人独立音轨，无需猜测说话人
- 支持完全离线：本地转写 + Ollama 写笔记
- 三种部署方式：桌面应用 / Docker / 单二进制服务器
- 自定义 AI 斜杠命令与签名 Webhook 扩展

## 适用场景

- 团队远程会议自动生成摘要与行动项
- 在家庭服务器/VPS 上自托管会议记录
- 需要按说话人归档和检索历史语音讨论

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Parley is a self-hosted bot that joins your Discord voice calls, transcribes each speaker,
> L22: - **It can run fully offline.** Transcribe on your own machine and write the notes with Ollama, or use a cloud prov

## 星数曲线

```mermaid
xychart-beta
    title "SakethKanchi/parley 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-24", "2027-01-02"]
    y-axis "stars" 35 --> 41
    line [36, 37, 38, 39, 40, 40]
```

2026-12-04 36 → 2027-01-02 40（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `6844bc23f3ac` · [字段定义](../../DATASET.md)*
