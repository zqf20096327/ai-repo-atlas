# spanflux/flintam

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/spanflux/flintam) · [官网](https://flintam.com) · 个人维护

**通过试错学习系统规则并改写规则发明新事物的推理引擎**

FlintAM 是一个开源的规则学习工具：对可试玩的游戏或可调用的服务进行实验，从行为观察中归纳出显式规则集，并在沙箱中重置被测对象后逐条改写规则来发明新游戏或生成测试用例。它提供 learn/invent/play/why/what-if/goal/diff 等命令，学习结果写入 behaviour.flint 与 schema.flint 文件，规则可读。支持通过 MCP server 接入 Claude Code/Codex 等 agent，支持 FlintAM Cloud 保存学习记忆。要求 Python 3.11+ 与 uv，Apache 2.0 许可，由 Spanflux LLC 维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过试错学习未知游戏规则并生成可玩的发明游戏（种子确定、可复现）
- 对运行中的 API 服务学习行为规则，发现崩溃并做 what-if 前向推演
- 提供 MCP server，可被 Claude Code/Codex 或任意 MCP agent 调用
- 规则以显式文件保存，学习失败结果一并公开

## 适用场景

- 在沙箱中对测试服务做 API 行为探索与崩溃发现
- 在 CI 中用 flint diff 对比新旧构建的行为规则变化
- 让 agent 通过 MCP 查询服务规则并预判改动影响

## 场景标签

 · 领域:AI 研究/软件测试工具

## 证据(README 行号)

> L5: FlintAM learns the rules of anything it can try and remembers all it finds, in the cloud, in Claude Code or Codex, o
> L122: In Claude Code or Codex, install FlintAM first (below), then the plugin. It starts FlintAM's MCP server, so your a
> L162: FlintAM learns while it plays. When something on screen doesn't match what its rules predicted, it proposes new ru

## 星数曲线

```mermaid
xychart-beta
    title "spanflux/flintam 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-28 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `c5c96f2f73d7` · [字段定义](../../DATASET.md)*
