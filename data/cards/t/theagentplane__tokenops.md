# theagentplane/tokenops

⭐ 86 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/theagentplane/tokenops) · [官网](https://tokenops.theagentplane.org) · 组织维护

**给编码 agent 做单次运行 token 预算管控与费用诊断的本地插件**

TokenOps 以插件形式嵌入九个编码 agent（Claude Code、Codex、Gemini CLI 等），为整个 agent 运行设置单一预算并在每次模型调用前执行检查，超出预算抛出 Halt 停止运行；内置十条策略，支持多进程共享预算的 control plane 模式。doctor 命令读取本地会话日志，定位消耗配额的具体 prompt 与成因并给出改进建议；saver 模式提供 RTK、输出裁剪、循环守卫等节省手段，可逐项开关并用 A/B 方式度量节省额。数据只读本地日志，不外发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整次运行单一预算，在每次模型调用前强制执行
- doctor 命令分析本地会话日志，定位高成本 prompt 与会话
- saver 模式（RTK/输出裁剪/循环守卫/恢复守卫等）逐项开关并可 A/B 度量
- 支持九个编码 agent，各 agent 功能覆盖度以表格标明

## 适用场景

- 限制 agent 工作流的单次运行花费，防止预算失控
- 查明编码助手配额被哪些 prompt 消耗、为何昂贵
- 在不改变 agent 其余代码的情况下接入预算管控

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L40: cheap steps that quietly add up to a surprisingly large bill. TokenOps sets
> L41: a single budget for the whole workflow and enforces it before every step,
> L172: TokenOps runs inside nine coding agents. Each plugin reads only local logs, needs Python 3.9+ on

## 星数曲线

```mermaid
xychart-beta
    title "theagentplane/tokenops 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-24", "2026-12-31"]
    y-axis "stars" 83 --> 87
    line [84, 85, 86, 86]
```

2026-12-02 84 → 2026-12-31 86（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `00ebbdd983f7` · [字段定义](../../DATASET.md)*
