# SawhneySatvik/opendive

⭐ 10 · Swift · MIT · 推送 2026-12-20 · [GitHub](https://github.com/SawhneySatvik/opendive) · [官网](https://opendive.satviksawhney.in) · 个人维护

**macOS 计算机使用 agent：规则+模型路由+动作校验**

面向 macOS 桌面的开源 computer-use agent：用户以语音或文本下达任务，原生 Swift 进程读取界面、选择步骤、检查目标并在每次动作前应用安全策略；规则处理已识别命令，自适应路由按需调用文本、规划或视觉模型，仅策略引擎可授权动作，确认请求超时视为拒绝。默认在模拟桌面上运行，支持 Practice/Assist/Copilot/Autonomous/Research 模式，提供 MCP stdio 工具与基准复现脚本。开发者预览仅源码分发，依赖 macOS 26 与 Xcode 26。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 规则+自适应模型路由+独立动作校验的三层机制
- 多角色模型分配（Actions/Planning/Screen reading/Computer use），密钥存于 Keychain
- 本地模型路线：Ollama/LM Studio/llama.cpp/vLLM 可配置
- MCP stdio 工具 run_task/observe/stop 与基准测量复现脚本

## 适用场景

- 在模拟桌面上练习和审查 agent 的自动化流程
- 用本地模型驱动桌面任务并控制成本上限
- 通过 MCP 从 CLI 触发任务并观察结果

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: OpenDive starts on a simulated desktop. Try opening a form or drafting a message without an API key or permission to
> L62: The agent observes, decides, acts and checks the outcome. Rules handle recognized commands. The adaptive router can
> L64: - Core contains the orchestrator, policy, simulator, providers and benchmarks.

## 星数曲线

```mermaid
xychart-beta
    title "SawhneySatvik/opendive 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 8 --> 11
    line [9, 10, 10]
```

2026-12-18 9 → 2026-12-24 10（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e0e4ecc98320` · [字段定义](../../DATASET.md)*
