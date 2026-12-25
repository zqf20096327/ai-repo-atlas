# Rikinshah787/open-skydive

⭐ 50 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Rikinshah787/open-skydive) · [官网](https://rikinshah787.github.io/open-skydive/) · 个人维护

**开源实时 computer-use agent：语音与屏幕驱动电脑完成任务**

用 Rust 编写的 macOS（Linux 实验、Windows 早期）实时 computer-use agent：读取屏幕视频与语音输入，点击、输入并语音回复，可经 Tailscale 从手机浏览器远程操作 Mac。默认用 Ollama 本地模型全本地运行，也可配置 OpenAI、Claude、OpenRouter、vLLM 等托管模型；支持 Gemini Live/OpenAI Realtime 实时通话、SKILL.md 技能、MCP 服务器、风险操作审批与终端防护。需 macOS 12.3+ 与 Rust 工具链，经 cargo 从源码运行或打包为 app。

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

- 语音+屏幕驱动的 computer-use agent，42ms 片上反应引擎（无模型环回）
- 可从手机浏览器实时通话与控制 Mac，经自有 Tailscale 网络访问
- 默认 Ollama 全本地运行，屏幕画面不离开本机
- SKILL.md 技能（内置 12 个）与 MCP 服务器工具扩展

## 适用场景

- 用语音指挥 Mac 完成打开应用、重命名文件、查天气等操作
- 出门在外时从手机远程查看并操作家里的 Mac
- 配置本地模型让屏幕数据不出本机的自动化

## 场景标签

`GUI 自动化` `语音 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An open-source, real-time computer-use agent for macOS (Linux experimental, Windows early), written in Rust. Run i
> L53: **Run it for real.** The default setup is fully local, using Ollama:
> L53: **Run it for real.** The default setup is fully local, using Ollama:

## 星数曲线

```mermaid
xychart-beta
    title "Rikinshah787/open-skydive 星数(近 10 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1 --> 54
    line [5, 17, 31, 34, 35, 38, 42, 44, 47, 50]
```

2026-12-16 5 → 2026-12-25 50（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `91e80ac98604` · [字段定义](../../DATASET.md)*
