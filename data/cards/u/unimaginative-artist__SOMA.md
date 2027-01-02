# unimaginative-artist/SOMA

⭐ 29 · HTML · MIT · 推送 2026-12-30 · [GitHub](https://github.com/unimaginative-artist/SOMA) · 个人维护

**本地优先的个人 AI 操作系统：记忆、建应用、直播与 P2P 发布**

SOMA 是一个运行在个人电脑上的本地优先、注重隐私的 AI 操作系统与 P2P 发布节点，打包了多个子系统：Aperture OS 桌面环境、Pulse IDE（观察/发布 Web 应用到 Gray Matter Network）、Studio 社区与直播、SOMA CT 认知终端（持久记忆与工具执行）、Twitch 共同主持与 OBS 语音。模型无关：可用本地 Ollama 或接入 DeepSeek/OpenAI/Anthropic/Gemini 等云 API；含引导式首次运行设置、72 个角色插件与知识包。需 Node.js 18+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 .gguf 模型自动扫描并一键注册到 Ollama
- Pulse IDE 生成的应用经安全扫描后一键发布到 P2P 网络 GMN
- 三层语音管线（ElevenLabs → 本地 GPU Siren → Windows Voice）驱动 Twitch/OBS 直播
- 72 个专家角色插件（108 agents）与领域知识包

## 适用场景

- 在本地替代多个云订阅工具统一管理对话、笔记与记忆
- 用自然语言让 AI 构建并发布 Web 应用到 P2P 网络
- 为 Twitch 直播配置本地 AI 共同主持与语音输出
- 通过知识包与角色插件扩展个人知识图谱

## 场景标签

`多智能体` `知识库管理` `知识图谱` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: SOMA is a local-first, privacy-respecting AI operating system and peer-to-peer publishing node that runs directly on
> L8: - **Model-Agnostic Runtime** — Works with local Ollama, auto-discovers unregistered `.gguf` model files on your driv
> L27: - **Pulse IDE & Gray Matter Network (GMN)** — A Warp-style AI coding workspace where SOMA writes, tests, and publis

## 星数曲线

```mermaid
xychart-beta
    title "unimaginative-artist/SOMA 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-04 29 → 2027-01-02 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4fe94f4f5a47` · [字段定义](../../DATASET.md)*
