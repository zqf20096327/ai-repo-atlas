# arslanfarooqui784-tech/ultron

⭐ 10 · Java · 推送 2026-11-26 · [GitHub](https://github.com/arslanfarooqui784-tech/ultron) · 个人维护

**个人自用的安卓+Windows 语音控制 AI 助手，带人工审批**

由作者为个人日常使用构建的语音控制 AI 助手，由 Java 原生 Android 应用（约 30 个类、11,300 行）与 Windows 上的 Python 服务器组成，二者经家庭 Wi-Fi 配对协同。功能包括读取并代回消息与来电、多模型请求路由（云端失败时回退到本地 Ollama 模型）、三级人工审批与紧急停止、英印地语语音识别与 TTS、提醒/例程/日历管理、拍照识物与笔记问答。运行需自备各模型 API 密钥，Android 端需用 SDK 命令行工具从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型路由：按响应速度排序，连续失败 3 次休眠 10 分钟，云端全败时回退本地 Ollama
- 三级审批的人工介入安全机制与紧急 STOP，拒绝 OTP 与支付操作
- 基于 Fish Audio TTS 的自定义语音、Hey ULTRON 唤醒词与会话模式
- 手机与 PC 配对：共享记忆、双向文件/剪贴板传输、手机控制 PC

## 适用场景

- 让 AI 助手代写并按发送者语言回复各平台消息
- 通过语音指令管理提醒、例程、日历与日常信息查询
- 手机拍照提问、翻译或基于个人笔记 PDF 出题复习

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: ULTRON is a voice-controlled personal AI assistant that I designed and built for my own daily use. It runs as a **na
> L15: |**Multi-model AI brain**|Routes each request across Gemini, Claude, ChatGPT, Grok (via OpenRouter) and Groq. Every

## 星数曲线

```mermaid
xychart-beta
    title "arslanfarooqui784-tech/ultron 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 10
    line [4, 5, 7, 8, 9, 9]
```

2026-12-25 4 → 2027-01-02 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5b30d256a918` · [字段定义](../../DATASET.md)*
