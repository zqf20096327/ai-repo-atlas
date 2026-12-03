# dragonked2/alphacode

⭐ 715 · Rust · MIT · 推送 2026-12-02 · [GitHub](https://github.com/dragonked2/alphacode) · [官网](https://alphacli.github.io/) · 个人维护

**终端里的开源 AI 编码代理：理解代码库、改文件、跑测试并验证**

用 Rust 编写的终端 AI 编码代理，工作循环为理解、计划、执行、观察、验证、报告：读取仓库、编辑文件、运行命令与测试、驱动真实 Firefox 会话与原生桌面应用，并以测试和 diff 自查结果。内置免费模型可无 API key 启动，也可接入 Claude、GPT、Gemini、DeepSeek、Ollama 等 OpenAI 兼容端点。提供交互式 TUI、非交互 `alphacode run`、JSON/NDJSON 输出、会话持久化与恢复、多代理 Swarm 模式及 Skills/MCP/hooks 扩展机制。连接 Firefox 需另装浏览器扩展。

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

- 内置免费模型，无需 API key 即可启动
- 40+ 内置代理工具，覆盖文件、shell、web、Firefox 与桌面 UI 自动化
- Swarm 多代理并行拆解大目标；会话可跨重启/崩溃/SSH 断连恢复
- 原生 Rust 单二进制，发布包内置 GUI，无需 Node.js

## 适用场景

- 在终端里让代理修复失败测试并自动重跑验证
- 让代理解释陌生代码库的结构与入口
- 用 Firefox 代理自动化测试网页表单
- 用 Swarm 模式从架构、安全、测试等角度并行分析项目

## 场景标签

`编码 Agent` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Built in Rust. Understands your codebase, edits files, runs commands and tests, drives a real Firefox session, con
> L111: **AlphaCode is a free, open-source AI coding agent written in Rust that runs in your terminal.** Instead of only s
> L156: |4|**Reason.** The model you chose (the built-in free AI or your own provider) decides the next action, including 

## 星数曲线

```mermaid
xychart-beta
    title "dragonked2/alphacode 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 417 --> 742
    line [513, 521, 526, 444, 571, 582, 587, 600, 610, 618, 623, 626, 628, 629, 631, 635, 640, 658, 674, 678, 682, 686, 691, 705, 709, 715]
```

2026-10-31 513 → 2026-12-03 715（+202）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `9f61916a5268` · [字段定义](../../DATASET.md)*
