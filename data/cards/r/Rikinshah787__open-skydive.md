# Rikinshah787/open-skydive

⭐ 44 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Rikinshah787/open-skydive) · [官网](https://rikinshah787.github.io/open-skydive/) · 个人维护

**macOS 上的开源实时 computer-use 语音/屏幕代理，可从手机操控**

用 Rust 编写的单二进制 computer-use agent：读取屏幕与麦克风，用户用语音或文字下达任务，代理执行点击、输入并语音回复；支持手机浏览器页面通过 Tailscale 远程操控，含 Approve/Cancel 危险步骤确认、密码/卡号字段审查与破坏性命令拦截。模型可全本地（Ollama）或接入托管 API（含 Gemini/OpenAI 实时通话）；带技能（SKILL.md）与 MCP 服务器扩展。需要 macOS 12.3+ 与 Rust 1.85+，Linux 实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 42 ms 本地反射引擎：模型下目标、本地感知点击，不经模型往返
- 默认全本地配置（Ollama，无需 API key），也可配置 OpenAI/Claude/OpenRouter/vLLM 等
- SKILL.md 技能（自带 12 个）与 MCP 服务器（stdio/streamable HTTP）扩展
- 手机浏览器页面：实时屏幕、语音通话、Approve/Cancel 与点击控制

## 适用场景

- 语音指挥 Mac 完成多步操作（改文件名、查天气、发邮件）
- 合盖后通过手机远程操控家里的 Mac
- 危险操作前需要人工 Approve/Cancel 审核的自动化

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An open-source, real-time computer-use agent for macOS (Linux experimental), written in Rust. Run it from anywhere
> L4: Talk or type. It sees your screen, clicks, types and talks back, and you can run it from your phone.
> L50: **Run it for real.** The default setup is fully local, using Ollama:

## 星数曲线

```mermaid
xychart-beta
    title "Rikinshah787/open-skydive 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 47
    line [5, 17, 31, 34, 35, 38, 42, 44]
```

2026-12-16 5 → 2026-12-23 44（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e91a93c73922` · [字段定义](../../DATASET.md)*
