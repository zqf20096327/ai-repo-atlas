# devladinci/saystack

⭐ 14 · TypeScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/devladinci/saystack) · [官网](https://devladinci.github.io/saystack/) · 个人维护

**给 LLM 聊天界面加语音输入/朗读/声控光效的 React 库**

面向 LLM 聊天界面的语音 I/O 组件集：把模型回复转为可朗读文本并分块流式播放，边读边高亮屏幕上的词，同时通过 WebSocket 或上传路径把用户语音流式录入输入框。朗读前由聊天模型改写数字、符号、代码为口语表达，录入后由模型做标点与语法清理。核心包无运行时依赖，引擎通过 ISttAdapter/ITtsAdapter 等接口接入任何 OpenAI 兼容 TTS/STT 服务。以多个 npm 包形式分发，pre-1.0，API 可能在次版本变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 回复分块流式朗读并逐词高亮（read-along）
- 流式听写录入与 LLM 驱动的录入清理
- OpenAI 兼容引擎适配层，各端点可指向不同服务器
- React Web 与 React Native 双端组件

## 适用场景

- 给自己的 LLM 聊天应用加语音听写和朗读
- 让模型回复中的数字、代码在朗读时转为口语
- 接入本地 OpenAI 兼容 TTS/STT 服务器搭建语音助手界面

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L10: Voice I/O for LLM chat UIs. Turn model output into speakable text, chunk it so playback can start
> L14: It is a set of small, separately installable pieces rather than a framework. `@saystack/core` has no
> L44: - **Engines behind a seam.** `ISttAdapter`, `ITtsAdapter` and `ISttRealtimeAdapter` are the only things

## 星数曲线

```mermaid
xychart-beta
    title "devladinci/saystack 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-31"]
    y-axis "stars" 13 --> 16
    line [15, 14, 14]
```

2026-12-02 15 → 2026-12-31 14（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8036d2ec9776` · [字段定义](../../DATASET.md)*
