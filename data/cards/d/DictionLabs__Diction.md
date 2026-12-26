# DictionLabs/Diction

⭐ 269 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/DictionLabs/Diction) · [官网](https://diction.one/self-hosted) · 组织维护

**自托管语音转文字网关，供 iPhone 语音键盘使用**

本仓库是 Diction iOS 语音键盘的自托管服务端（gateway）：以 Docker 运行，接收键盘流式上传的音频，调用 Parakeet 或 Whisper 等语音模型生成转写文本回传手机；音频传输加密，转写后即丢弃。可将文本交给 Ollama 或 OpenAI 兼容模型做润色、一键修正与 AI 聊天；另提供作者训练的 Raccoon 模型在 CPU 上去除口头填充词（个人非商业免费）。运行需约 3 GB 内存、2 GB 磁盘，无需显卡。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Docker 部署的转写网关，无需 GPU（约 3 GB 内存）
- 兼容 OpenAI 转写 API，可从脚本调用
- 支持 Parakeet（25 种欧洲语言）与 Whisper（99 种）
- Raccoon 模型在 CPU 上清理转写中的口头填充词（16 种语言）

## 适用场景

- 在家庭服务器上自托管 iPhone 语音输入的转写服务
- 让语音数据不离开自己的设备与服务器
- 无 GPU 机器上运行语音识别与转写清理

## 场景标签

`语音识别` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L35: Diction is a keyboard for your iPhone that you can talk to. Tap the mic in any app, say what you mean, and get text
> L39: **This repo is the part you run yourself.** It's a small server, the Diction gateway, that sits between the keyboar
> L44:     gateway -- "audio" --> speech["🎙️ Speech model<br>Parakeet, Whisper…"]

## 星数曲线

```mermaid
xychart-beta
    title "DictionLabs/Diction 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 267 --> 270
    line [268, 269, 269]
```

2026-12-24 268 → 2026-12-26 269（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `62cf6b759673` · [字段定义](../../DATASET.md)*
