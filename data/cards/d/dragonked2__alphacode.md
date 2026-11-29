# dragonked2/alphacode

⭐ 691 · Rust · MIT · 推送 2026-11-28 · [GitHub](https://github.com/dragonked2/alphacode) · [官网](https://alphacli.github.io/) · 个人维护

**终端里的免费开源 AI 编码 Agent，免 API key 即可启动**

用 Rust 编写的终端 AI 编码 Agent：读取仓库、规划任务、编辑文件、运行命令与测试，并可驱动 Firefox 浏览器与原生桌面应用，最后以测试与 diff 审查自证结果。内置免费模型无需 API key，也可接入 Claude、GPT、Gemini、DeepSeek、Ollama 等 OpenAI 兼容端点。提供 Swarm 多 Agent 并行模式、40+ 内置工具、会话持久化与恢复、MCP/技能扩展机制，单会话内存占用约 28 MB。面向希望在终端中让 AI 直接完成编码任务的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置免费模型，无需 API key 与注册即可使用
- 40+ 内置工具：文件、shell、web、Firefox 浏览器与桌面 UI 自动化
- Swarm 模式将大目标拆分给并行 Agent
- 会话持久化，可在重启、崩溃、SSH 断连后恢复

## 适用场景

- 让 Agent 修复失败测试并运行验证
- 通过 Firefox 自动化测试 Web 应用的表单
- 用 Swarm 模式从架构、安全、测试、性能多角度并行分析项目
- 不配置 API key 快速体验终端编码 Agent

## 场景标签

`编码 Agent` `多智能体` `浏览器自动化` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Built in Rust. Understands your codebase, edits files, runs commands and tests, drives a real Firefox session, con
> L9: **No API key needed to start.** Or bring Claude, GPT, Gemini, DeepSeek, GitHub Copilot, OpenRouter, Ollama, LM Studi
> L111: **AlphaCode is a free, open-source AI coding agent written in Rust that runs in your terminal.** Instead of only s

## 星数曲线

```mermaid
xychart-beta
    title "dragonked2/alphacode 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 420 --> 715
    line [478, 479, 491, 504, 513, 521, 526, 444, 571, 582, 587, 600, 610, 618, 623, 626, 628, 629, 631, 635, 640, 658, 674, 678, 682, 686, 691]
```

2026-10-27 478 → 2026-11-29 691（+213）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `de5511c4bc7f` · [字段定义](../../DATASET.md)*
