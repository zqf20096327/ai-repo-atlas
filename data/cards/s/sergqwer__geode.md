# sergqwer/geode

⭐ 18 · C++ · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/sergqwer/geode) · [官网](https://geode.tifu.xyz) · 个人维护

**在 Android 手机本地运行大模型、Agent、歌曲与图像生成的应用**

Geode 是一个完全离线运行的 Android 应用，在手机上运行 LLM 对话、语音识别/合成、歌曲生成（YuE2/ACE-Step）和图像生成（FLUX.2 klein）。自带为手机硬件编写的推理引擎，支持 CPU（NEON）、Adreno GPU（OpenCL）与 Hexagon NPU（HVX/HMX），可单用或两者协同。每个对话带 Debian proot Linux 的 Agent，可执行命令、编辑文件、操控 Chromium 浏览器。提供 OpenAI/Anthropic 兼容 API 服务器。要求 Android 11+、arm64，许可为 AGPL-3.0，通过 Google Play 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研推理引擎覆盖 CPU（NEON）/Adreno GPU（OpenCL）/Hexagon NPU（HVX/HMX），可双后端协同
- 内置 Debian（proot）Agent：执行命令、写文件、操控手机 Chromium 浏览器
- 支持 11 个模型下载管理、按 RAM 给出可运行判定、增量更新
- OpenAI/Anthropic 兼容本地 API 服务器与局域网网页聊天

## 适用场景

- 无网络/无云端环境下在手机上离线对话与文档问答
- 在手机上生成歌曲和图片并逐段编辑
- 让 Agent 在手机本地沙箱中执行命令、搜索网页、操作浏览器

## 场景标签

`浏览器自动化` `图像生成` `文档问答` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Big AI models, an agent, a voice, a songwriter and an image generator that run entirely on your Android phone.
> L36: Geode runs large language models on a phone. It needs no server: the app, the model and the agent's tools stay on t
> L88: - **Agent**: every chat has its own Linux (Debian, run through proot). The agent runs commands, installs packages,

## 星数曲线

```mermaid
xychart-beta
    title "sergqwer/geode 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 19
    line [6, 7, 8, 9, 11, 12, 15, 17, 18, 18]
```

2026-12-04 6 → 2027-01-02 18（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d739c3b8eeca` · [字段定义](../../DATASET.md)*
