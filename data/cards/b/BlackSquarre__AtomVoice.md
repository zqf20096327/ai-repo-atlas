# BlackSquarre/AtomVoice

⭐ 20 · Swift · NOASSERTION · 推送 2026-11-22 · [GitHub](https://github.com/BlackSquarre/AtomVoice) · [官网](https://atomvoice.atomicleap.cn/) · 个人维护 · 中文 README

**隐私优先的 macOS 语音听写工具：按键说话即转文字**

面向 Mac 用户的轻量语音听写菜单栏应用：按住或点按快捷键录音，识别文本直接注入任意应用的输入位置。提供三种识别引擎——Apple Speech（可强制端侧、分段滚动突破 1 分钟限制）、Sherpa-ONNX 离线本地识别（按需下载模型、CoreML 后端、闲置自动卸载）、以及可选的豆包/OpenAI 云端 ASR；另支持 OpenAI 兼容与 Anthropic API 的 LLM 文本润色。应用本体不做历史存储，API Key 存于 Keychain。要求 macOS 14+，提供 Release 安装包、Homebrew cask 与源码构建，未经公证需手动放行 Gatekeeper。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Sherpa-ONNX 完全离线本地识别，支持第三方模型导入与 CoreML 后端
- 三种引擎可切换，云端失败自动回退 Apple Speech
- LLM 润色支持 10 个内置预设（含 Ollama 本地）与自定义提供商
- 应用包小于 3 MB，无后台守护进程

## 适用场景

- 在任何 Mac 应用里用语音替代打字输入长句
- 不想上云时用离线引擎做隐私语音输入
- 对识别文本做 LLM 润色修正同音字与标点

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L8:  Lightweight, privacy-first voice dictation that types into any Mac app, with no time limit.
> L36: - **Apple Speech Recognition** — system engine with streaming, optional on-device mode, and **segmented rolling** t
> L37: - **Sherpa-ONNX** — fully offline local engine with language-specific model presets, CPU/CoreML backends, on-demand

## 星数曲线

```mermaid
xychart-beta
    title "BlackSquarre/AtomVoice 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-22 20 → 2026-12-21 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8954fbcd371c` · [字段定义](../../DATASET.md)*
