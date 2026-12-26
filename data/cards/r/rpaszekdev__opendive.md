# rpaszekdev/opendive

⭐ 4 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/rpaszekdev/opendive) · [官网](https://opendive.sh) · 个人维护

**macOS 语音+屏幕 AI 代理：看屏代操作或示范**

面向 macOS 14+ 的开源语音与屏幕代理：按住 ⌃Space 语音或键入指令，代理读取屏幕流后自动点击、输入、滚动，Guide 模式仅以画圈、箭头和高亮示范操作。架构上由 planner 模型逐行生成命令，经安全门控后由本地执行器执行；支持 Dry-run、Background、Drive、Guide 四种模式，Esc 两次全停。支持多种模型供应商与本地模型，提供 Swift 菜单栏应用与 Python CLI 双形态，MCP server 可供其他代理调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连续屏幕流（仅传变化帧）+ 逐行流式命令执行
- 四种模式（Dry-run/Background/Drive/Guide）与安全门控、Esc 两次急停
- 支持 OpenAI/Anthropic/Gemini/OpenRouter/Ollama/LM Studio/vLLM 等模型后端
- MCP server 暴露屏幕观看与操作能力给 Claude Code、Cursor 等代理

## 适用场景

- 用语音让代理替我完成 Mac 上的点击和输入操作
- 让代理在屏幕上画箭头教我怎么完成某个操作
- 先用 dry-run 预览代理将执行的操作再实际运行

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L6: **OpenDive is a free, open-source (MIT) voice and screen agent for macOS, and an alternative to OpenAI Skydive.** Ho
> L34: - **Sees the screen and acts.** It clicks, types, scrolls, drags and opens apps, inside the app it works on while y

## 星数曲线

```mermaid
xychart-beta
    title "rpaszekdev/opendive 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9a9747fb8202` · [字段定义](../../DATASET.md)*
