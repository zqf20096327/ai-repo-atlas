# dragonked2/alphacode

⭐ 795 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/dragonked2/alphacode) · [官网](https://alphacli.github.io/) · 个人维护

**终端里的开源 AI 编码 agent：读写代码、跑测试并自行验证**

用 Rust 编写的终端 AI 编码 agent：读取代码库、编辑文件、运行命令与测试、驱动 Firefox 浏览器会话、控制桌面应用，并复验自身改动，以循环方式执行“理解-规划-执行-观察-验证”。内置 AlphaCloud 免费模型层，无需 API key 即可启动；也可切换到 54+ 提供商（含本地模型），支持 Swarm 多 agent 并行、40+ 工具、技能/MCP/hook 扩展、会话断点恢复，提供桌面/Web GUI。MIT 许可，提供 Windows/macOS/Linux 一键安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40+ 内置 agent 工具：文件、shell、web、浏览器、桌面 UI
- AlphaCloud 免费内置模型层，无 API key/注册即可运行
- Swarm 模式将大目标拆分到并行 agent；会话可跨重启/SSH 断连恢复
- 驱动真实 Firefox 会话与原生桌面应用自动化

## 适用场景

- 在终端里让 agent 修复 bug 并运行测试验证
- 不注册 API key 免费试用 AI 编码助手
- 用 Firefox 自动化完成网页操作任务
- 多个 agent 并行拆解大型重构目标

## 场景标签

`编码 Agent` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9: **A free Claude Code alternative built in Rust.** AlphaCode reads your codebase, edits files, runs commands and test
> L144: **AlphaCode is a free, open-source AI coding agent written in Rust that runs in your terminal.** Instead of only s

## 星数曲线

```mermaid
xychart-beta
    title "dragonked2/alphacode 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 645 --> 808
    line [658, 674, 678, 682, 686, 691, 705, 709, 715, 728, 735, 746, 753, 752, 760, 761, 760, 762, 763, 766, 772, 780, 782, 787, 795, 795]
```

2026-11-24 658 → 2026-12-23 795（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `268a482e704c` · [字段定义](../../DATASET.md)*
