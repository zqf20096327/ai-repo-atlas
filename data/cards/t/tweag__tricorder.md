# tweag/tricorder

⭐ 72 · Haskell · MIT · 推送 2026-11-24 · [GitHub](https://github.com/tweag/tricorder) · 组织维护

**为 Haskell 开发者与 LLM 编码代理提供构建诊断反馈的 CLI/TUI 工具**

面向 Haskell 项目的开发反馈工具：在每次代码变更后持续构建、呈现诊断信息并运行测试，支持 cabal 与 stack 项目，多包项目自动发现组件。提供面向人类的 tricorder ui TUI 实时界面与面向代理的 CLI/SKILL；构建由后台 daemon 承担，多个客户端（TUI、status 命令）通过 socket 共享同一构建状态；tricorder status --json 输出机器可读结果；tricorder source 可从磁盘定位依赖模块源码。配置经 .tricorder.yaml 或 CLI 参数，支持 Linux 与 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tricorder ui TUI 实时展示构建统计
- 提供 SKILL 供编码代理经 CLI 使用
- 后台 daemon 共享构建状态，多客户端免重复构建
- status --json 机器可读输出与多包项目自动发现

## 适用场景

- Haskell 开发时持续获得构建与诊断反馈
- 让 Claude Code/Copilot 等编码代理读取构建诊断
- 多包 Haskell 项目的跨包构建与测试

## 场景标签

 · 领域:开发工具/编程语言生态

## 证据(README 行号)

> L3: Tricorder aims to empower users developing programs with Haskell and LLM
> L17: - **Designed for agents** - A `SKILL` is provided to inform agentic usage via
> L39: - **Machine-readable output** - Using `tricorder status --json` we can get

## 星数曲线

```mermaid
xychart-beta
    title "tweag/tricorder 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-20", "2026-11-26", "2026-12-01"]
    y-axis "stars" 65 --> 73
    line [66, 67, 68, 66, 68, 70, 71, 72, 72]
```

2026-10-29 66 → 2026-12-01 72（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8abcf44fa842` · [字段定义](../../DATASET.md)*
