# Pranab-kr/koeji

⭐ 3 · Rust · 推送 2026-12-28 · [GitHub](https://github.com/Pranab-kr/koeji) · [官网](https://pranab-kr.github.io/koeji/) · 个人维护

**给桌面用户的离线语音听写工具：按键说话即转文字**

Rust/GPUI 编写的桌面听写应用，按 Ctrl+Alt+K 开始/停止录音并将转写文本粘贴到当前应用。支持本地离线推理（Whisper/Parakeet 转写，本地 LLM 改写，Vulkan GPU 与 CPU 后端）或云服务商（Groq/OpenAI/Gemini 及 OpenAI 兼容端点），转写与改写两阶段可分别配置。改写模式含 Raw/Clean/Structured/Custom。模型从 Hugging Face 下载并校验 SHA-256；转写历史存于本地未加密 SQLite，默认保留 30 天。提供 Windows 安装包/便携版与 Linux 便携包/Arch 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地离线转写与改写：Whisper/Parakeet + 本地 LLM，Vulkan GPU 加速并自动回退 CPU
- 转写与改写两阶段独立配置服务商，支持 OpenAI 兼容端点
- 四种改写风格（Raw/Clean/Structured/Custom）与本地词表替换规则
- 历史记录本地 SQLite 存储，保留期可选 7–365 天

## 适用场景

- 在任何编辑器或应用里按键说话、粘贴文字完成听写
- 无网络或隐私要求下全程本地语音转文字
- 把口语草稿自动整理成清单/笔记结构

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: Dictate into the app you’re using. Press **Ctrl+Alt+K**, speak, and press it again to paste the transcript. Koeji ca
> L36: Choose local transcription and either **Raw** or a local rewriter. Local inference targets x86_64 processors with A

## 星数曲线

```mermaid
xychart-beta
    title "Pranab-kr/koeji 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `60ac380246b1` · [字段定义](../../DATASET.md)*
