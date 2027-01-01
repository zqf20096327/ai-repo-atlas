# dragonked2/alphacode

⭐ 805 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/dragonked2/alphacode) · [官网](https://alphacli.github.io/) · 个人维护

**终端里的开源 AI 编码 agent，Rust 编写，可接 54+ 模型提供方**

AlphaCode 是以 Rust 编写、运行于终端的开源 AI 编码 agent：读取代码库、编辑文件、执行命令与测试、驱动真实 Firefox 会话、控制桌面应用并自查结果，按理解-规划-执行-观察-验证的循环产出报告，支持会话持久化恢复、Swarm 多 agent 并行、Skills/MCP/hooks 扩展。内置 AlphaCloud 免费模型层无需 API key 即可启动，也可切换到 54+ 提供方或本地模型；MIT 许可，提供 macOS/Linux/Windows 一行安装脚本与 GUI 工作台。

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

- 内置 AlphaCloud 免费模型层，安装即用无需 API key
- 支持 54+ 提供方及本地模型（Ollama、LM Studio、OpenAI 兼容端点）
- 40+ 内置工具覆盖文件、shell、web、浏览器与桌面自动化
- Swarm 模式将大目标拆分给并行 agent，会话可跨重启恢复

## 适用场景

- 在终端里让 agent 修复失败测试并运行验证
- 通过 Firefox 自动化操作网站或控制桌面应用
- 用 Swarm 模式并行拆解大型编码目标
- 在 CI 中以 JSON/NDJSON 输出模式运行编码任务

## 场景标签

`编码 Agent` `GUI 自动化` `模型网关` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: **A free Claude Code alternative built in Rust.** AlphaCode reads your codebase, edits files, runs commands and test
> L144: **AlphaCode is a free, open-source AI coding agent written in Rust that runs in your terminal.** Instead of only s
> L163: An **AI coding agent** is different from an autocomplete tool or a chatbot. You describe a goal in plain English, 

## 星数曲线

```mermaid
xychart-beta
    title "dragonked2/alphacode 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 706 --> 814
    line [715, 728, 735, 746, 753, 752, 760, 761, 760, 762, 763, 766, 772, 780, 782, 787, 795, 797, 799, 800, 802, 803, 805, 805]
```

2026-12-03 715 → 2027-01-01 805（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8fd8af2fb819` · [字段定义](../../DATASET.md)*
