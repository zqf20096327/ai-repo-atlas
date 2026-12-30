# zeroclaw-labs/zeroclaw

⭐ 33,939 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/zeroclaw-labs/zeroclaw) · [官网](https://www.zeroclaw.com/) · 组织维护

**自托管个人 AI 助手运行时：单 Rust 二进制部署**

ZeroClaw 是一个 agent 运行时，以单个 Rust 二进制形式配置运行。它接入 LLM 提供商（Anthropic、OpenAI、本地 Ollama 等约 20 个），通过 30+ 通道（Discord、Telegram、Matrix、邮件、语音、webhook、CLI）收发消息，经工具（shell、浏览器、HTTP、GPIO 硬件、MCP 服务器）执行动作。默认自主级别为 supervised，中风险操作需批准，支持工作区边界、OS 级沙箱与工具收据；提供 TOML 配置、systemd 服务注册与 Web dashboard。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,420 位贡献者
- 涨星:近 1 天 **+4**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 单 Rust 二进制的 agent 运行时，本地持有密钥与数据
- 30+ 消息通道与 20 个左右可插拔模型提供商，含 fallback 路由
- supervised 自主级别、OS 级沙箱（Landlock/Bubblewrap/Seatbelt/Docker）与工具收据
- GPIO/I2C/SPI/USB 硬件外设支持（Raspberry Pi、STM32、Arduino、ESP32）

## 适用场景

- 在自有机器上部署跨 Discord/Telegram/邮件的私人助手
- 通过 TOML 配置切换本地 Ollama 或云端提供商并设置 fallback
- 在树莓派/ESP32 上驱动 GPIO/I2C/SPI 外设的 agent 项目

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: ZeroClaw is an agent runtime — a single Rust binary you configure and run. It talks to LLM providers (Anthropic, Op
> L69: - **Provider-agnostic** — model providers are pluggable. Configure Anthropic, OpenAI, local Ollama, or any OpenAI-c

## 星数曲线

```mermaid
xychart-beta
    title "zeroclaw-labs/zeroclaw 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 33622 --> 33967
    line [33650, 33657, 33669, 33673, 33681, 33688, 33697, 33707, 33725, 33739, 33748, 33760, 33767, 33781, 33791, 33812, 33822, 33828, 33840, 33866, 33886, 33898, 33903, 33911, 33922, 33927, 33939]
```

2026-12-01 33,650 → 2026-12-30 33,939（+289）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `7d3973f21af7` · [字段定义](../../DATASET.md)*
