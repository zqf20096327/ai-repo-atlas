# Rikinshah787/open-skydive

⭐ 55 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Rikinshah787/open-skydive) · [官网](https://rikinshah787.github.io/open-skydive/) · 个人维护

**开源 macOS 实时 computer-use agent：语音指挥电脑自动操作**

以 Rust 编写的实时计算机操作代理：读取屏幕、点击、输入并语音回复，支持从手机浏览器经 Tailscale 远程查看与控制。模型可选本地 Ollama 或托管服务，实时通话模式接入 Gemini/OpenAI Realtime API。安全机制包括危险操作前等待用户批准、终端命令审查、密码字段暂停输入。内置 42ms 本地反射引擎处理高响应操作，支持 SKILL.md 技能与 MCP 服务器扩展工具。默认本地模型下屏幕数据不出本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地反射引擎中位反应 42ms，无需模型往返
- 发送/发布/支付/删除等操作前强制等待用户批准
- 支持 Ollama/OpenAI/Claude/OpenRouter/vLLM 等模型后端
- SKILL.md 技能格式（与 Claude skills 兼容）与 MCP 服务器扩展

## 适用场景

- 用语音让电脑执行打开应用、查信息、重命名文件等任务
- 通过手机远程查看并控制 Mac 屏幕
- 本地模型下保持屏幕数据不出机的自动化操作
- 接入 MCP 服务器扩展文件系统等工具能力

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An open-source, real-time computer-use agent for macOS (Linux experimental, Windows early), written in Rust. Run i
> L4: Talk or type. It sees your screen, clicks, types and talks back, and you can run it from your phone.
> L53: **Run it for real.** The default setup is fully local, using Ollama:

## 星数曲线

```mermaid
xychart-beta
    title "Rikinshah787/open-skydive 星数(近 14 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 60
    line [5, 17, 31, 34, 35, 38, 42, 44, 47, 50, 52, 53, 55, 55]
```

2026-12-16 5 → 2027-01-02 55（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7cbd991b3f0b` · [字段定义](../../DATASET.md)*
