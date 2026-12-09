# aosama/astronomical

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/aosama/astronomical) · [官网](https://getastronomical.com) · 个人维护

**Apple Silicon Mac 上的本地大模型运行器：内存不够时从 SSD 流式读取**

面向 Apple silicon Mac 的免费桌面应用：用户设定模型内存上限，选择模型后在本地聊天；当模型超出内存时，应用将部分权重保留在 SSD 并按需读取，且不降低模型精度。支持文本/编码、图像生成、语音与嵌入模型（当前基于 Qwen3.5/3.6、FLUX.2 Klein、Qwen-Image、Kokoro 等），提供菜单栏驻留与 Observatory 控制页。应用经 Apple 签名公证，以 DMG 安装包分发，亦可从源码构建；声明为实验性，单人单会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 设定 RAM 上限后运行大于内存的模型，SSD 按需流式读取
- 兼容 OpenAI/Anthropic API 的本地接口（127.0.0.1:6732），可接入 claude/codex/opencode 等编码工具
- 支持文本、图像、语音、嵌入等多类模型，不降精度运行
- 提示、回复与模型均留在本地，仅接受本机连接

## 适用场景

- 在内存有限的 Mac 上私密运行超出内存的大模型
- 把本地模型作为云端模型的替代接入编码 agent
- 用 CLI 命令行调用本地模型的对话、图像与语音能力

## 场景标签

`图像生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L7: Astronomical is a free app for Apple silicon Macs. You tell it how much memory it may use, pick a model, and start c
> L31: Astronomical can stand in for a cloud model in tools that speak the OpenAI or Anthropic API.
> L63: - **It is experimental.** One person, one conversation at a time. Supported models today are chat and coding models

## 星数曲线

```mermaid
xychart-beta
    title "aosama/astronomical 星数(近 7 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-12-04", "2026-12-07", "2026-12-09"]
    y-axis "stars" 22 --> 32
    line [23, 24, 27, 28, 29, 31, 31]
```

2026-11-10 23 → 2026-12-09 31（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `dbbf62adf6c1` · [字段定义](../../DATASET.md)*
