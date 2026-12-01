# firish/claude_code_vs

⭐ 111 · C# · MIT · 推送 2026-11-04 · [GitHub](https://github.com/firish/claude_code_vs) · [官网](https://marketplace.visualstudio.com/items?itemName=firish.bridgev1) · 个人维护 · 中文 README

**把 Claude Code CLI 接入 Visual Studio 2026 的 IDE 集成扩展**

社区开发的非官方 Visual Studio 2026 扩展，实现 Claude Code 的集成协议中 IDE 一侧：Claude 的修改在 VS 原生 diff 窗口中以 accept/reject 方式处理，扩展把编译器诊断、选区上下文、Output 窗口内容提供给 CLI，并允许 Claude 读取和驱动 VS 调试器（断点、单步、数据断点、附加进程），通过 Roslyn 提供语义代码导航与已求值的项目图，经由 Test Explorer 发现、运行和调试单元测试。`claude` CLI 本身承担 agent 工作，扩展仅为其提供 IDE 通道，当前仅支持 VS 2026。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude 编辑在 VS 原生 diff 窗口单步 accept/reject，右窗格可先编辑再接受
- Claude 可读取运行时状态并（可选）驱动 VS 调试器：单步、断点、数据断点、附加进程
- 基于 Roslyn 的语义导航：查找引用、转到定义、调用/类型层次结构
- 面板显示连接状态、编辑决策、token 用量与费用估算；UI 含简体中文

## 适用场景

- 在 Visual Studio 2026 中让 Claude 直接读编译错误与构建输出并修复
- 让 Claude 驱动调试器定位输出中不可见的运行时 bug
- 让 Claude 通过 Test Explorer 运行测试并在失败处停下排查
- 以 diff 审查方式接受、编辑或附带反馈拒绝 Claude 的修改

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Bring Claude Code into **Visual Studio 2026**. The `claude` CLI does the agent work. This extension is the IDE half 
> L9: **Status:** community project, not affiliated with Anthropic. Visual Studio 2026 only for now. Tested against `claud
> L17: Claude Code ships first-class IDE integration for VS Code and JetBrains, but not Visual Studio. This extension impl

## 星数曲线

```mermaid
xychart-beta
    title "firish/claude_code_vs 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-20", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 101 --> 112
    line [102, 103, 102, 105, 106, 107, 108, 109, 110, 111, 111]
```

2026-10-29 102 → 2026-12-01 111（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `ae9c10af55af` · [字段定义](../../DATASET.md)*
