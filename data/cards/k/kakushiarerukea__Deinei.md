# kakushiarerukea/Deinei

⭐ 23 · TypeScript · MIT · 推送 2026-11-12 · [GitHub](https://github.com/kakushiarerukea/Deinei) · [官网](https://x.com/DeineiDev) · 个人维护

**本地 AI 伴侣应用：长期记忆 RAG + Live2D/VRM 3D 形象 + 实时语音**

面向消费级 GPU（8GB+ 显存）的完全本地运行的 AI 伴侣应用，整合本地 LLM 推理（llama.cpp）、基于 ChromaDB 的长期记忆父子检索 RAG、分支隔离的世界线对话树、Live2D Cubism 与 VRM 三种 3D 形象渲染，以及本地零样本 TTS（Irodori-TTS）与口型同步。通过 16 块遗忘滑动压缩机制在 16,384 token 上下文内实现长期对话；安装器按显存容量自动生成运行配置文件。推理、记忆、渲染、语音均在本地完成，仅初始安装、开关 Web 搜索及 STT 首次使用时访问外部网络。默认模型与文档针对日语环境优化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 长期记忆 RAG：ChromaDB 父子检索（ruri-v3-310m 嵌入），Fact/Episode 二层搜索
- 有向木世界线分离：分支回退/编辑时防止记忆污染
- Live2D Cubism 3/4 与 VRM 3D（three-vrm）双形象渲染，支持拖放导入
- 本地零样本 TTS（24kHz）与 Web Audio FFT 口型/情绪同步

## 适用场景

- 在本地电脑上与带记忆的 AI 角色持续对话
- 用 Live2D/VRM 3D 形象和语音与 AI 伴侣互动
- 在手机/平板上通过认证网关或 Tailscale 远程访问本地伴侣

## 场景标签

`聊天机器人` `RAG` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L7:  ローカルLLM推論 × 長期記憶RAG × Live2D / VRM 3D × リアルタイム音声合成
> L29: > 本ソフトウェアは、LLM推論・長期記憶ベクトルDB（ChromaDB）・Live2D/VRM描画・TTS音声合成のすべてがPCローカル内で完結する設計です。
> L41: |・**Irodori-TTS (24kHz)**: ローカル完結の高品質ゼロショット音声合成 ・**先行キャッシュパイプライン**: 非同期処理により発話待機時間を最小化 ・**Web Audio API 口パク連動**: FF

## 星数曲线

```mermaid
xychart-beta
    title "kakushiarerukea/Deinei 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-07", "2026-12-22", "2026-12-24"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-25 20 → 2026-12-24 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e3caeff7f0b3` · [字段定义](../../DATASET.md)*
