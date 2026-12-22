# Rikinshah787/open-skydive

⭐ 42 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Rikinshah787/open-skydive) · [官网](https://rikinshah787.github.io/open-skydive/) · 个人维护

**macOS 上的实时语音+屏幕 computer-use agent，手机亦可操控**

以 Rust 编写的开源 computer-use agent：读取屏幕画面与语音输入，由模型决定并执行点击、输入等操作，可直接对计算机下指令并观看执行过程。默认走本地 Ollama 模型，也可配置 OpenAI/Anthropic/OpenRouter/vLLM 等托管模型；内置 42ms 本地反射引擎、点击校验、危险操作审批机制；提供手机浏览器页面经 Tailscale 远程操控，支持 Skills 与 MCP 工具扩展。Linux 为实验性支持。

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

- 42ms 本地 reflex 引擎（无模型参与循环）
- Skills (SKILL.md) 与 MCP server 工具扩展
- 危险操作（发送/支付/删除）需用户 Approve
- 默认全本地 Ollama 路径，无需 API key

## 适用场景

- 语音对 Mac 下指令并观看执行
- 手机浏览器远程操控 Mac
- 自动化桌面多步任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An open-source, real-time computer-use agent for macOS (Linux experimental), written in Rust. Run it from anywhere
> L4: Talk or type. It sees your screen, clicks, types and talks back, and you can run it from your phone.
> L50: **Run it for real.** The default setup is fully local, using Ollama:

## 星数曲线

```mermaid
xychart-beta
    title "Rikinshah787/open-skydive 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 45
    line [5, 17, 31, 34, 35, 38, 42]
```

2026-12-16 5 → 2026-12-22 42（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7133f5e95bda` · [字段定义](../../DATASET.md)*
