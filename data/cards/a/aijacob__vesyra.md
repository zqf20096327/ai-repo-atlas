# aijacob/vesyra

⭐ 4 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/aijacob/vesyra) · 个人维护

**给 coding agent 的控制平面：从桌面/手机统一驱动、审批与省 token**

VESYRA 是一个自托管的 Web 控制平面，把本机已登录的 coding agent（Claude Code、Codex、本地模型、任意 ACP agent）统一接入一个可在桌面或手机打开的应用。核心机制：逐次工具调用的策略引擎与审批流（含硬封锁模式）、精确 token 计量与每日/线程预算、发送前 prompt 瘦身与简洁回复指令、按仓库状态指纹缓存 Plan 回答、基于规则的 auto-switch 路由与限额回退。安全侧提供本地账号/配对、HttpOnly cookie、哈希链审计日志与秘密信息脱敏。Node 20+，无遥测，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个工具调用经策略引擎审批，硬封锁破坏性/外泄模式
- 实时 token 计量与每日 USD/线程 token 预算（80% 警告、100% 阻断）
- 发送前 prompt 瘦身与本地路由，路由本身零 token
- 本地模型双路径：WebGPU 浏览器加载或自动检测 Ollama/LM Studio/llama.cpp/vLLM

## 适用场景

- 从手机审批桌面 coding agent 的下一步操作
- 为团队/个人控制 agent 的每日 token 花费
- 用本地模型承接简单问题以节省 API 预算
- 在受限网络环境下以配对码/角色管理多设备访问

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4: The frugal, secure control plane for coding agents. Drive Claude Code, Codex, free local models and any ACP agent fr
> L16: VESYRA runs the agents already signed in on your machine and puts them behind one fast web app you can open on your
> L39: |**Auto-switch**|Optional router sends each message to the right agent, model and effort using rules you control (t

## 星数曲线

```mermaid
xychart-beta
    title "aijacob/vesyra 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e1d2f650d6b5` · [字段定义](../../DATASET.md)*
