# dragonked2/alphacode

⭐ 762 · Rust · MIT · 推送 2026-12-13 · [GitHub](https://github.com/dragonked2/alphacode) · [官网](https://alphacli.github.io/) · 个人维护

**终端里的开源 Rust AI 编码 Agent，可接 54+ 模型提供商**

用 Rust 编写的终端 AI 编码 Agent：读取仓库、规划任务、编辑文件、运行命令与测试、驱动真实 Firefox 会话与原生桌面应用，并以测试和 diff 复核自身改动。提供 40+ 内置工具、Swarm 多 Agent 并行模式、可断点续传的会话、Skills/MCP/hooks 扩展机制。支持接入 54+ 云端提供商或本地模型（OpenAI 兼容端点）。通过脚本一键安装，附 GUI 工作台；面向希望在工作流中直接使用编码 Agent 的开发者。捆绑免费 AI 层已退役，需自行配置提供商凭据。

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

- 40+ 内置 Agent 工具（文件、shell、web、UI）
- Swarm 模式将大目标拆分给并行 Agent
- 驱动 Firefox 会话与原生桌面应用自动化
- 会话持久化，可在重启/崩溃/SSH 断连后恢复

## 适用场景

- 在终端里让 Agent 修 bug、补测试并复核 diff
- 用 Firefox 自动化测试网页表单
- 自动化桌面应用操作（如计算器）
- 多视角并行分析代码库架构与安全

## 场景标签

`编码 Agent` `多智能体` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L112: **AlphaCode is a free, open-source AI coding agent written in Rust that runs in your terminal.** Instead of only s
> L9: **Connect any of 54+ providers — or run a local model.** Claude, GPT, Gemini, DeepSeek, GitHub Copilot, OpenRouter, 

## 星数曲线

```mermaid
xychart-beta
    title "dragonked2/alphacode 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 610 --> 775
    line [623, 626, 628, 629, 631, 635, 640, 658, 674, 678, 682, 686, 691, 705, 709, 715, 728, 735, 746, 753, 752, 760, 761, 760, 762]
```

2026-11-15 623 → 2026-12-14 762（+139）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `d9640fe6578e` · [字段定义](../../DATASET.md)*
