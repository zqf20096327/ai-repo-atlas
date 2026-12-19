# NotNull92/hera-agent-unity

⭐ 30 · C# · Apache-2.0 · 推送 2026-10-29 · [GitHub](https://github.com/NotNull92/hera-agent-unity) · 个人维护

**让 AI 编码 agent 通过 CLI 检查与操作运行中的 Unity 编辑器**

用 Go 编写的 CLI 工具，在 AI 编码 agent（Codex、Claude Code、Cursor、Copilot 等 shell 能力 agent）与运行中的 Unity Editor 之间架桥：提供状态/Console/Scene/组件/资产读取，场景与 GameObject 修改、C# 执行、EditMode/PlayMode 测试、Play Mode 控制、截图与 uGUI 输入合成回放，并以审批 token 约束破坏性操作。针对 agent 上下文提供紧凑输出（约 49–93 token 的读取基线），支持 Unity 6.6+，2022.3 需 opt-in Developer Mode。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- observe→change→run→verify→repair 闭环命令（status/console/scene/editor play/test）
- 紧凑输出设计：list --compact 约 93 token、find_gameobjects --ids 49–55 token
- 支持 Unity 6.6+，2022.3 经 Developer Mode opt-in 可用并附验证证据
- 可扩展 [HeraTool] 项目自定义命令，破坏性操作需 approval token

## 适用场景

- 让 agent 写完 Unity C# 后自查编译、Console 错误与测试结果
- 通过自然语言 agent 自动化场景搭建、UI 复刻与动画制作
- 在 Play Mode 中合成并回放键鼠输入序列验证交互

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14:  Codex, Claude, Cursor, Copilot, AntiGravity, and other shell-capable agents can inspect your live Unity Editor, ch
> L46: Hera does not replace Unity and it does not replace the coding agent. It connects the two so the agent can work wit
> L159: The normal production path is a CLI. Any agent that can run shell commands can use it.

## 星数曲线

```mermaid
xychart-beta
    title "NotNull92/hera-agent-unity 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-20 30 → 2026-12-19 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `20ef1766603a` · [字段定义](../../DATASET.md)*
