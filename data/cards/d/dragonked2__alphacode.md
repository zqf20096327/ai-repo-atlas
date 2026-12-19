# dragonked2/alphacode

⭐ 780 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/dragonked2/alphacode) · [官网](https://alphacli.github.io/) · 个人维护

**终端里的开源 AI 编码 Agent：理解代码库、改文件、跑测试并自校验**

Rust 编写的终端 AI 编码 Agent：读取项目、规划任务、编辑文件、运行命令与测试、驱动真实 Firefox 会话与桌面应用，并以测试与 diff 证据报告结果。核心循环为理解-规划-执行-观察-验证，会话持久化到磁盘可跨重启恢复；支持 Swarm 多 Agent 并行、Skills/MCP/hooks 扩展，风险操作经权限确认。通过脚本一行安装或从源码构建，GUI 版随发布二进制预构建。免费层已退役，使用各 provider 需自备凭证并可能产生费用。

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

- 54+ provider 接入或本地模型，OpenAI 兼容端点可用
- 40+ 内置 agent 工具：文件、shell、web、浏览器与桌面 UI
- Swarm 模式将大目标拆分到并行 agent
- 会话持久化，可在重启、崩溃、SSH 断开后恢复

## 适用场景

- 在终端里让 agent 修复失败的测试并跑通整个测试套件
- 用自然语言让 agent 解释陌生代码库的结构与入口
- 让 agent 驱动 Firefox 自动化测试 Web 表单
- 用 Swarm 从架构、安全、测试、性能多视角并行分析应用

## 场景标签

`编码 Agent` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Built in Rust. Understands your codebase, edits files, runs commands and tests, drives a real Firefox session, con
> L112: **AlphaCode is a free, open-source AI coding agent written in Rust that runs in your terminal.** Instead of only s

## 星数曲线

```mermaid
xychart-beta
    title "dragonked2/alphacode 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 617 --> 794
    line [631, 635, 640, 658, 674, 678, 682, 686, 691, 705, 709, 715, 728, 735, 746, 753, 752, 760, 761, 760, 762, 763, 766, 772, 780]
```

2026-11-20 631 → 2026-12-19 780（+149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `41adb21d8fcc` · [字段定义](../../DATASET.md)*
