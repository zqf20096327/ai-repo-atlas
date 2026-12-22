# loopai-hq/pulsar

⭐ 22 · C++ · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/loopai-hq/pulsar) · 组织维护

**Mac 上本地运行 Qwen/Glimmer/Inkling 模型的推理引擎**

面向 Apple Silicon（M3 及更新）的本地 LLM 推理引擎，Splash 的分支并加入更快的 Metal GPU 内核。以预编译 tar.gz 分发，一条命令启动 OpenAI/Anthropic 兼容 API 服务器，内置五个开源模型的 DFlash2 投机解码草稿，并附带一键接入 OpenCode/Claude Code/Codex 的编码代理入口。限制：仅限 macOS、24 GB 以上内存、源码构建需完整 Xcode，Muse Glimmer 暂为纯文本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 OpenAI 与 Anthropic 兼容 API 提供本地推理服务
- 五个模型各一条 serve 命令，自动下载模型与 DFlash2 草稿
- 一键启动 OpenCode/Claude Code/Codex 编码代理连接
- 附 .claude/skills 安装/启停 Pulsar 的 agent skill

## 适用场景

- 在 MacBook 上本地跑 Qwen/Muse Glimmer 模型并暴露 API 给应用
- 用本地模型驱动 OpenCode/Claude Code 等编码代理
- 对比不同引擎在同一硬件上的吞吐表现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  The fastest way to run Qwen, Inkling and Muse Glimmer on a Mac.
> L42: Open <http://127.0.0.1:8000> to chat. The server speaks the OpenAI and Anthropic APIs, so most apps can use it as i
> L147: A model writes one token (a word or part of one) at a time. Pulsar pairs it with a small draft model that guesses 

## 星数曲线

```mermaid
xychart-beta
    title "loopai-hq/pulsar 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-22"]
    y-axis "stars" 11 --> 23
    line [12, 14, 15, 16, 21, 22, 22]
```

2026-11-23 12 → 2026-12-22 22（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1d6655536ef0` · [字段定义](../../DATASET.md)*
