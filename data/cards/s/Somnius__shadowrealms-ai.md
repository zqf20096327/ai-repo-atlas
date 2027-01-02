# Somnius/shadowrealms-ai

⭐ 23 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Somnius/shadowrealms-ai) · 个人维护

**自托管的 World of Darkness AI 讲述人：本地 LLM 跑团**

以 Flask/Web 应用形式自托管的跑团平台，用 AI Storyteller 主持 World of Darkness 编年史（Classic oWoD Revised 与 V5 两种规则）。骰池由服务器从角色卡计算并在聊天中投掷；角色卡、血奴卡、PDF 导出、邀请码与权限管理齐备。语言模型经 llama-swap 或 LM Studio 在本机运行，按角色分派（英语/希腊语讲述人、翻译、分类器），ChromaDB + bge-m3 做长期记忆与规则书检索；语音含 Piper/TTS 朗读与 Whisper/tinyasr 转录，支持英语与希腊语。需 Linux 与 NVIDIA GPU，Docker 或原生两种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 LLM 驱动的 AI Storyteller，按角色分派多模型（英语/希腊语/翻译/分类器）
- ChromaDB + bge-m3 嵌入实现长期记忆与规则书 RAG 检索
- 服务器执行骰子投掷并实现 Classic/V5 规则细节（Hunger 骰、botch 判定等）
- 语音闭环：TTS 朗读、录音转录（Whisper/GPU 或 tinyasr/CPU）与希腊语纠错

## 适用场景

- 和朋友自托管跑一次 Vampire: The Masquerade 线上团
- 在本地 GPU 上跑 LLM 讲述人，让剧情数据留在自己机器上
- 希腊语/英语混开的国际团，需要实时翻译与语音

## 场景标签

`聊天机器人` `RAG` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L44: ShadowRealms AI is a web app for running World of Darkness chronicles with an AI Storyteller. You host it yourself,
> L89: - English with Strata Qwen4-35B-A3B (about 155 tokens/s, a reply in about 2.7 s once loaded), Greek with `llama-kri
> L91: - Long-term memory and rule-book search with multilingual `bge-m3` embeddings in ChromaDB.

## 星数曲线

```mermaid
xychart-beta
    title "Somnius/shadowrealms-ai 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-12-03 21 → 2027-01-02 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a2c1116a7296` · [字段定义](../../DATASET.md)*
