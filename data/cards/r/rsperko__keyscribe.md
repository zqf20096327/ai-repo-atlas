# rsperko/keyscribe

⭐ 18 · Swift · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/rsperko/keyscribe) · [官网](https://rsperko.github.io/keyscribe/) · 个人维护

**macOS 本地优先语音听写应用，按键说话即出文字**

KeyScribe 是 macOS 菜单栏应用：按住快捷键说话，松开后转写文本直接插入当前光标位置。默认使用设备端语音模型，音频不出本机、无遥测；支持口述编辑指令（换行、撤销、插入剪贴板）与本地替换/词汇表管线。可选 BYOK 重写模式（Cleanup/Email/Markdown 等）通过用户自配的 OpenAI 兼容 provider 润色文本。要求 macOS 15+ 且 Apple silicon，提供 Homebrew、DMG 与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按住-说话-松开的系统级听写，转写整体插入，一次 Cmd-Z 可撤销
- 口述编辑指令（scratch that、verbatim、插入剪贴板）在本地完成，无需 LLM
- 按触发键/应用/窗口标题/口述后缀路由到不同模式管线
- 语音模型可选 Parakeet、Whisper、Apple Speech、Qwen3-ASR、Cohere Transcribe 家族

## 适用场景

- 在任意输入框免打字口述文字
- 口述一句后自动整理成邮件或 Markdown
- 隐私敏感场景下完全离线听写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L6: KeyScribe turns speech into finished text wherever you type. Hold a key, say the thought, release,
> L53: |**Plain Dictation without an LLM**|The default mode inserts the transcript with live edits, vocabulary, and replac
> L127: hotkey -> microphone -> selected speech model -> local pipeline -> optional BYOK rewrite -> atomic insert

## 星数曲线

```mermaid
xychart-beta
    title "rsperko/keyscribe 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-10", "2026-12-17", "2026-12-19", "2026-12-21"]
    y-axis "stars" 13 --> 19
    line [14, 15, 16, 17, 18, 18]
```

2026-11-22 14 → 2026-12-21 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bf770301d0d2` · [字段定义](../../DATASET.md)*
