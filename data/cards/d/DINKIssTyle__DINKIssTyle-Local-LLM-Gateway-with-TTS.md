# DINKIssTyle/DINKIssTyle-Local-LLM-Gateway-with-TTS

⭐ 14 · Go · 推送 2026-12-24 · [GitHub](https://github.com/DINKIssTyle/DINKIssTyle-Local-LLM-Gateway-with-TTS) · 个人维护

**集成本地 LLM 与 Supertonic TTS 的网关式聊天服务器**

以 Wails 构建的本地 LLM 网关/聊天服务器：接入 LM Studio 与 OpenAI 兼容 API 等模型提供方，内置 Supertonic2 高质量 TTS（CPU 多线程、韩文发音词典、实时流式合成）。核心机制为 FTS5+向量混合检索的长期记忆、用户画像记忆与基于评分的智能遗忘系统；工具运行时在应用内执行网页搜索、记忆与系统工具，无需在 LM Studio 注册 mcp.json，并支持图像上传的视觉分析。通过源码构建发布于 macOS/Windows/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FTS5+Vector 混合检索实现长期记忆高速召回
- 用户画像记忆与评分制智能遗忘系统
- Supertonic2 CPU 多线程 TTS 与实时流式语音合成
- 应用内工具运行时，LM Studio 与 OpenAI 兼容提供方共享同一工具权限目录

## 适用场景

- 把本地 LLM 变成带长期记忆的私人语音助手
- 在对话中结合网页搜索与图像分析
- 让多个模型提供方共享统一的工具与记忆系统

## 场景标签

`语音合成` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: DKST LLM Chat Server는 강력한 지능형 기능을 결합한 차세대 로컬 LLM 웹 인터페이스입니다. LM Studio, OpenAI 호환 API 등 다양한 모델 공급자와 앱 내부 도구 런타임, Sup
> L23: ### 3. 고성능 TTS (Supertonic2)
> L63:  * **챗봇 접속 (UI)**: `https://localhost:8080`

## 星数曲线

```mermaid
xychart-beta
    title "DINKIssTyle/DINKIssTyle-Local-LLM-Gateway-with-TTS 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d4bd29abf5ce` · [字段定义](../../DATASET.md)*
