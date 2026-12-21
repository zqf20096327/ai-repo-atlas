# sacredbanana/AmigaGPT

⭐ 82 · C · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/sacredbanana/AmigaGPT) · 个人维护

**AmigaOS/MorphOS 上的多供应商 AI 客户端**

运行于 AmigaOS 3.x/4.1 与 MorphOS 的原生 AI 客户端，基于 MUI 框架构建界面。支持多家 AI 供应商进行文本对话与图像生成，带 Agent 模式（执行 AmigaDOS 命令、读写文件、调用 ARexx 与远程 MCP 服务器）、代码解释器、网页搜索与语音朗读（云端 TTS 与本地 narrator.device/flite.device）。提供 ARexx 编程接口。安装需下载 LHA 压缩包并运行自带安装器，依赖 AmiSSL、TCP/IP 栈、MUI 3+ 及多个 MUI 自定义类库，并需自备所选供应商的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多供应商聊天与图像生成：OpenAI、Google Gemini、xAI Grok、Anthropic Claude 及 OpenAI 兼容本地服务器
- Agent 模式：运行 AmigaDOS 命令、编辑文件、发送 ARexx 命令、调用远程 MCP 服务器
- 语音输出支持云端 TTS 与本地离线合成（narrator.device v34/v37、flite.device）
- ARexx 集成，可从外部脚本程序化控制

## 适用场景

- 在 Amiga 或 MorphOS 机器上与 AI 对话和生成图像
- 用 Agent 模式在 Amiga 上代为执行命令和文件操作
- 通过 ARexx 脚本把 AI 能力集成进现有 Amiga 工作流
- 为旧款 Amiga 程序生成语音朗读

## 场景标签

`AI 助手` `图像生成` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L3: AmigaGPT is a versatile multi-provider AI client for AmigaOS 3.x, 4.1 and MorphOS. This powerful tool brings the cap
> L11: **AmigaGPT** supports multiple AI providers for chat: **OpenAI** (o1, o3, o4, GPT-5, GPT-4o, GPT-4 and GPT-3.5), **
> L19: The **Agent** tab turns the model into an agent that works on your Amiga: it runs AmigaDOS commands, reads, writes 

## 星数曲线

```mermaid
xychart-beta
    title "sacredbanana/AmigaGPT 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-09", "2026-12-17", "2026-12-21"]
    y-axis "stars" 79 --> 83
    line [80, 81, 82, 82]
```

2026-11-22 80 → 2026-12-21 82（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `75fb9fa36120` · [字段定义](../../DATASET.md)*
