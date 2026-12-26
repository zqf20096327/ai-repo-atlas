# Rikinshah787/open-skydive

⭐ 50 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Rikinshah787/open-skydive) · [官网](https://rikinshah787.github.io/open-skydive/) · 个人维护

**macOS 上的开源实时电脑操作 agent，语音与屏幕驱动**

用 Rust 编写的 computer-use agent：读取屏幕画面，接收语音或文字指令，执行点击、输入等操作并语音回复，可从手机浏览器经 Tailscale 远程控制。默认走本地 Ollama（qwen3-vl），也支持 OpenAI、Anthropic、OpenRouter、LM Studio/vLLM 等托管模型。内建点击校验与 Jev 决策模型提升点击落点准确性；发送、支付、删除等操作需用户批准。Linux 为实验性，Windows 处于早期阶段。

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

- 语音+屏幕实时输入，支持手机浏览器经 Tailscale 远程操控
- 默认全本地运行（Ollama + qwen3-vl），也支持多家托管模型
- 点击前经 Accessibility 校验，Jev 决策模型处理无名控件
- 支持 SKILL.md 格式技能与 MCP server 工具扩展

## 适用场景

- 语音指挥电脑完成搜索、改文件名等日常操作
- 发送、支付、删除前需人工批准的自动化操作
- 在手机上远程查看并控制 Mac 上的任务执行
- 接入本地模型实现屏幕数据不出机的私密运行

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An open-source, real-time computer-use agent for macOS (Linux experimental, Windows early), written in Rust. Run i
> L53: **Run it for real.** The default setup is fully local, using Ollama:

## 星数曲线

```mermaid
xychart-beta
    title "Rikinshah787/open-skydive 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1 --> 54
    line [5, 17, 31, 34, 35, 38, 42, 44, 47, 50, 50]
```

2026-12-16 5 → 2026-12-26 50（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fbbf236336ef` · [字段定义](../../DATASET.md)*
