# DictionLabs/Diction

⭐ 272 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/DictionLabs/Diction) · [官网](https://diction.one) · 组织维护

**自托管语音转文字服务器，为 iPhone 语音键盘提供本地转录**

Diction 仓库包含 Diction gateway（网关服务器），位于 iPhone 键盘与语音模型之间：以 Docker 运行，流式接收语音并调用 Parakeet 或 Whisper 模型生成转录文本，传输加密并支持 Tailscale/HTTPS、设备配对锁定。可选接入 Ollama 或 OpenAI 兼容模型做文本清理（AI cleanup）、Polish 与聊天；另提供自研清理模型 Raccoon（444 MB、16 语言、CPU 运行）。要求约 3 GB 内存与磁盘、iOS 17+ iPhone，无需显卡。MIT 许可，另有 Diction Cloud 托管版。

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

- Docker 一键部署的语音转录网关，无需 GPU（约 3 GB 内存/磁盘）
- 支持 Parakeet（25 种欧洲语言）与 Whisper（99 种语言）语音模型
- 可接入 Ollama/OpenAI 兼容模型做文本清理、Polish 与 AI 聊天
- 自研 Raccoon 转录清理模型，CPU 运行、16 语言、个人非商用免费

## 适用场景

- 在家庭服务器/树莓派上自托管语音听写，替代云端服务
- iPhone 全局键盘内语音输入并自动去除语气词
- 局域网外通过 Tailscale/Cloudflare 隧道安全使用自己的转录服务
- 用 OpenAI 转录 API 兼容接口接入自己的脚本

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L35: Diction is a keyboard for your iPhone that you can talk to. Tap the mic in any app, say what you mean, and get text
> L39: **This repo is the part you run yourself.** It's a small server, the Diction gateway, that sits between the keyboar

## 星数曲线

```mermaid
xychart-beta
    title "DictionLabs/Diction 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 267 --> 271
    line [268, 269, 270, 270]
```

2026-12-24 268 → 2027-01-02 270（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b24391c148f7` · [字段定义](../../DATASET.md)*
