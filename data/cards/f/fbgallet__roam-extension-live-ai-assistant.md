# fbgallet/roam-extension-live-ai-assistant

⭐ 63 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/fbgallet/roam-extension-live-ai-assistant) · 个人维护

**Roam Research 笔记工具的 AI 助手扩展：在写作处直接调用 LLM**

Roam Research 的扩展，将 LLM 功能集成进 Roam 的笔记界面而非仅提供聊天窗口：语音听写与实时转录、表格单元格/行列的 AI 填充、图片生成编辑与文字提取、在任意块或选区上运行约 50 个内置提示（翻译/总结/改写等）。Chat 面板可拖放块、页面、查询结果作为上下文，支持工具调用、网络搜索及多个 LLM 相互辩论。用户自带 API key 按量付费，或通过 Ollama / OpenAI 兼容服务器运行免费本地模型。语音转录、TTS 等特定功能要求 OpenAI key。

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

- 在块、表格、图片、链接引用等 Roam 界面各处直接调用 LLM
- 语音听写与实时转录，图片生成/编辑/OCR
- Chat 面板可拖放块/页面/查询结果作为上下文，支持工具调用
- 自带 API key 按量付费，或经 Ollama 运行本地免费模型

## 适用场景

- 在笔记块中直接翻译、总结、改写内容
- 语音听写并实时转写进笔记块
- 对图片生成、编辑或提取文字
- 让多个 LLM 对同一笔记问题辩论并互相改进答案

## 场景标签

`AI 助手` `AI 写作` `语音识别` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L3: **AI integrated throughout Roam, not just in a chat.** Live AI brings the major LLMs to where you already write and 
> L13: Use the model of your choice with your own API key: no subscription, you pay only for what you use (probably just a

## 星数曲线

```mermaid
xychart-beta
    title "fbgallet/roam-extension-live-ai-assistant 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 62 --> 64
    line [63, 63]
```

2026-12-04 63 → 2027-01-02 63（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5d3d71b5a010` · [字段定义](../../DATASET.md)*
