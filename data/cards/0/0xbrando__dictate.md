# 0xbrando/dictate

⭐ 20 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/0xbrando/dictate) · 个人维护

**Apple Silicon Mac 本地语音输入工具：按键说话、松开即粘贴**

面向 Apple Silicon Mac 的开源语音听写工具：按住快捷键说话，松开后文字直接粘贴到任意应用。语音识别在本地运行，支持 Apple Neural Engine helper（Homebrew 安装时编译）与 MLX 后端（Parakeet v3、Whisper），另用本地 LLM 做文本清理（标点、语法、翻译、Bullet Points 等风格）。模型从 Hugging Face 下载后可完全离线使用，无账号、订阅或 API key。提供 Python/pip、Homebrew 与预览版独立 App 三种安装方式，文本处理默认不出本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按住说话、松开粘贴的 push-to-talk 交互，可离线使用
- Apple Neural Engine helper 在 M5 Max 上 40 ms 转录 4.24 秒音频（自测数据）
- 本地 LLM 清理：标点/语法修正、翻译、Bullet Points/Professional 等写作风格
- 通过 Universal Clipboard 跨 Mac 粘贴听写文本

## 适用场景

- 在邮件、聊天、文档中用语音替代打字
- 8 GB 内存 Mac 关闭 LLM 清理仅用语音识别
- 说英文输出西班牙语等多语言翻译场景
- 两个 Mac 之间借助 Universal Clipboard 快速转写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Free, open-source voice dictation for Apple Silicon Macs.
> L11: Watch the 23-second Dictate demo. The Apple Neural Engine helper transcribed 3.36 seconds of speech in 38 ms on an 
> L124: Your speech engine always goes first. In **Clean Up**, Dictate checks transcripts of up to eight words for capital

## 星数曲线

```mermaid
xychart-beta
    title "0xbrando/dictate 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-04 20 → 2027-01-02 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `feb0f215bb2d` · [字段定义](../../DATASET.md)*
