# nagisanzenin/nonhuman

⭐ 168 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/nagisanzenin/nonhuman) · 组织维护

**为编码 Agent 提供的 700-token 节省 token 模式技能**

以单个约 700-token 技能文件形式分发的编码 Agent 模式：通过 5 条操作规则（合并工具调用、削减叙述性输出、保留类型签名与安全防护、压缩工具输出）减少 Agent 运行的模型调用次数与计费 token。README 给出基于 16 个 held-out SWE-Bench Pro Python 任务的基准数据，在 Claude Code 与 Antigravity 两个运行环境上报告成本下降且 16/16 通过；提供预注册标准与 verify.py 复现脚本。限制：真实仓库任务仅覆盖 Python，n=1/臂，结果基于前沿推理模型。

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

- 单个约 700-token 技能文件，适配多种编码 Agent 与 IDE
- 5 条操作规则：减少调用数、削减叙述输出、保留安全防护
- 提供预注册基准数据（SWE-Bench Pro 16 任务）与 verify.py 复现脚本
- 支持社区提交基准结果并附自动化 CI 校验脚本

## 适用场景

- 降低编码 Agent 日常任务的计费 token 开销
- 为其他模型或 Agent 运行环境补充基准测试并提交结果
- 在保留安全校验与错误处理的前提下精简 Agent 产出

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L3: **Agent-first coding mode. One 700-token skill for any coding agent.**
> L39: Agent-written code is increasingly read only by agents. Comments, padding, narration, and extra round-trips serve a
> L45: |**01**|**Fewer calls**|Batch independent tool calls; read targeted ranges once; one edit per file; verify once; ch

## 星数曲线

```mermaid
xychart-beta
    title "nagisanzenin/nonhuman 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16"]
    y-axis "stars" 106 --> 173
    line [111, 138, 142, 145, 146, 149, 150, 151, 154, 168]
```

2026-12-02 111 → 2026-12-16 168（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `aae6280c7e2b` · [字段定义](../../DATASET.md)*
