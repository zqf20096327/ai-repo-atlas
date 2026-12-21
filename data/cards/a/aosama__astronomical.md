# aosama/astronomical

⭐ 33 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/aosama/astronomical) · [官网](https://getastronomical.com) · 个人维护

**让 Apple Silicon Mac 在内存上限内运行超内存大模型的应用**

面向 Apple Silicon Mac 的本地聊天应用：用户设定模型 RAM 上限，超出部分保留在 SSD 并按需读取，不做隐藏量化降低精度。支持聊天/编程/图像生成/语音/嵌入等多类模型，模型按需下载且数据不出本机。可充当 OpenAI 或 Anthropic API 兼容的本地端点接入编码工具，提供 `astronomical` 命令行（对话、图像、语音、模型管理），菜单栏常驻并通过浏览器页面控制。当前为实验性项目，一次仅支持一人一个对话，仅支持基于 Qwen3.5/3.6、FLUX.2 Klein、Qwen-Image、Kokoro/Phonon 等的模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 设定 RAM 上限后超内存模型可从 SSD 按需流式读取
- 不降低模型精度以节省内存
- 兼容 OpenAI/Anthropic API，可接入 claude/codex/opencode/copilot 等编码工具
- 提示词、回复与模型均留在本地，仅接受本机连接

## 适用场景

- 在内存有限的 Mac 上私下运行大于可用内存的本地模型
- 给编码 agent 提供本地模型端点替代云端模型
- 通过命令行做文本对话、图像生成与语音合成

## 场景标签

`聊天机器人` `图像生成` `语音合成` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L7: Astronomical is a free app for Apple silicon Macs. You tell it how much memory it may use, pick a model, and start c
> L63: - **It is experimental.** One person, one conversation at a time. Supported models today are chat and coding models

## 星数曲线

```mermaid
xychart-beta
    title "aosama/astronomical 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-12-04", "2026-12-07", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 27 --> 34
    line [28, 29, 31, 32, 33, 33]
```

2026-11-22 28 → 2026-12-21 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5cbbd7c881c6` · [字段定义](../../DATASET.md)*
