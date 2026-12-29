# Evilander/Audrey

⭐ 27 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Evilander/Audrey) · [官网](https://www.npmjs.com/package/audrey) · 个人维护

**为 Claude Code/Codex 提供 Agent 持久记忆与动作检查的引擎**

Audrey 以 npm 包形式为 Codex 与 Claude Code 安装 hooks，形成本地记忆闭环：会话开始注入记忆简报、提示词中提取持久记忆、工具调用前用 Guard 核对既往失败与规则、调用后记录脱敏结果，空闲时执行整合。记忆分情景/语义/程序三类，带置信度、来源与衰减机制；grounding 检查记忆引用的文件路径与 npm script 是否仍存在。SQLite 内置于 Node，demo 无需 API key 与网络。Guard 错误默认 fail-open，分类器并非操作系统沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PreToolUse 阶段的 Guard 检查，按动作指纹匹配既往失败并附证据 ID
- 记忆分情景/语义/程序三类，带置信度、矛盾可见与衰减机制
- grounding 校验记忆引用的仓库路径与 package script 是否存在
- 只读命令分类器免检查，非只读命令持续受 Guard 管控

## 适用场景

- 避免新会话重复踩到上周修过的部署坑
- 让编码 Agent 跨会话保留项目偏好与流程记忆
- 删除/重命名文件后排查记忆是否失效
- 将重复出现的模式固化为团队可审阅的仓库规则

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Audrey gives Codex and Claude Code one local, evidence-backed memory loop:
> L32: audrey install --host auto
> L50: |Session starts|Injects a compact, agent-scoped memory briefing|

## 星数曲线

```mermaid
xychart-beta
    title "Evilander/Audrey 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-28", "2026-12-29"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-30 26 → 2026-12-29 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c06b79081b66` · [字段定义](../../DATASET.md)*
