# anshuman-pandey/open-granola

⭐ 18 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/anshuman-pandey/open-granola) · [官网](https://github.com/anshuman-pandey/open-granola) · 个人维护

**本地会议笔记本：Whisper 转写 + 可选本地/云端模型生成纪要**

以 Tauri + React + Rust 构建的桌面会议笔记本（Apache-2.0），目前为开发预览版。流程为麦克风录音→本地 whisper.cpp 转写→选定模型生成纪要，转写文本在摘要前先落库，摘要失败可重试；会议库存于本地 SQLite，支持关键词搜索、检索问答、行动项、JSON 导入与 Markdown 导出。摘要路线内置本地 Qwen，也支持 LM Studio、OpenAI API、Claude API、自定义 OpenAI 兼容端点与实验性 ChatGPT 登录。限制：模型需手动安装，无打包安装器承诺，说话人识别、向量搜索、日历集成未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 whisper.cpp 转写，转写先于摘要保存，失败可重试
- 多条摘要路线：内置 Qwen / LM Studio / OpenAI / Claude / OpenAI 兼容端点 / ChatGPT 登录
- 本地库含关键词搜索、检索问答、行动项与 Markdown/JSON 导出
- 密钥存于 OS 凭证存储，无遥测与云同步

## 适用场景

- 会议录音并离线生成可检索的纪要与行动项
- 对隐私敏感场景用本地模型完成转写与摘要
- 将会议纪要导出为 Markdown 接入个人笔记流程

## 场景标签

`知识库管理` `语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L16: **Development preview.** Open Granola records your microphone, transcribes with local Whisper, and turns the transc
> L22: - **Microphone transcription:** local `whisper.cpp`, timestamped transcript segments and a visible live transcript.
> L34: Transcription and summarization perform different jobs. **Local Whisper is currently required for recording with ev

## 星数曲线

```mermaid
xychart-beta
    title "anshuman-pandey/open-granola 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-31", "2027-01-02"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-12-03 16 → 2027-01-02 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7e6f143cd27d` · [字段定义](../../DATASET.md)*
