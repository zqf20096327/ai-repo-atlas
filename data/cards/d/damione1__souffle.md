# damione1/souffle

⭐ 30 · Rust · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/damione1/souffle) · [官网](usesouffle.app) · 个人维护

**macOS 本地会议转录与语音输入工具，数据不出设备**

面向 macOS Apple Silicon 用户的本地语音工具：系统音频实时转录会议并区分说话者（Me/Them），支持 Kyutai/Whisper/Parakeet 引擎；按键即说的听写可直接插入任意应用光标处，默认经本地 LLM 润色。实验性摘要由 Apple Intelligence 或 Ollama 在设备上生成决策与待办。导出 Markdown/JSON/SRT/VTT，内置只读 MCP server 供 Claude 等客户端读取历史。无账号、无 API key、离线可用；日历集成、会话自动启停、崩溃恢复。摘要功能默认关闭，长会议质量仍在评估。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端实时会议转录，系统音频捕获区分 Me/Them，无需虚拟音频设备
- 听写 pill 直接插入任意应用，本地 LLM 润色与自定义提示模板
- 内置 souffle-mcp 只读 server，供 Claude Desktop/Code 等客户端检索会议历史
- 无头 CLI：转录 WAV、基准测试、摘要与压缩会议记录

## 适用场景

- 会议中实时生成区分说话者的文字记录并导出字幕/文档
- 在聊天、邮件、终端里用快捷键语音输入并自动润色
- 通过 MCP 客户端让 AI 助手检索和总结历史会议记录
- 离线环境下转录与存档语音内容

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Private speech-to-text for macOS, local by default.
> L22:  Live meeting transcription running fully on-device, separating Me from Them in real time
> L33: - **Experimental summaries and compaction**, off by default. Enable **Summarization** in Settings > AI to reveal pr

## 星数曲线

```mermaid
xychart-beta
    title "damione1/souffle 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-21"]
    y-axis "stars" 26 --> 31
    line [27, 28, 29, 30, 30]
```

2026-11-22 27 → 2026-12-21 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5d9783955e75` · [字段定义](../../DATASET.md)*
