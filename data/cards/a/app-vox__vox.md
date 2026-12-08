# app-vox/vox

⭐ 37 · TypeScript · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/app-vox/vox) · [官网](https://usevox.app/) · 组织维护

**本地 Whisper 语音转文字工具，音频不出设备**

面向 macOS/Windows 用户的菜单栏语音转文字应用：按住快捷键说话，whisper.cpp 在本机完成转录，可选接入 LLM 对转写文本做纠错、去填充词或按自定义提示词处理（翻译、整理为笔记等），结果自动粘贴到当前应用。需先在设置中下载 Whisper 模型（tiny 到 large 可选）并授予麦克风与辅助功能权限；AI 纠错为可选功能，需自备 OpenAI 兼容端点或 AWS Bedrock 凭据。Linux 支持尚未发布。许可证为 FSL-1.1-ALv2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- whisper.cpp 本地转录，音频不上传设备
- 自定义提示词可按场景切换（医疗、技术、翻译等）
- 支持 OpenAI 兼容端点与 AWS Bedrock 作为可选 LLM 纠错
- 按住/切换两种录音模式与自动粘贴

## 适用场景

- 会议记录或灵感速记，不打字直接口述
- 医疗场景保留专业术语的临床笔记口述
- 语言学习者实时翻译并纠正口语
- 离线环境下进行语音输入

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: Open-source voice-to-text app with local Whisper transcription and AI-powered correction.
> L14: Hold a keyboard shortcut, speak, and Vox transcribes your voice locally using whisper.cpp, optionally corrects it w
> L52: - **🔒 100% Local transcription** — Powered by whisper.cpp, audio stays on your device

## 星数曲线

```mermaid
xychart-beta
    title "app-vox/vox 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-14", "2026-11-26", "2026-11-28", "2026-12-08"]
    y-axis "stars" 32 --> 38
    line [33, 34, 35, 36, 37, 37]
```

2026-11-08 33 → 2026-12-08 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a94d5de314f7` · [字段定义](../../DATASET.md)*
