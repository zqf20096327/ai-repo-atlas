# jo-inc/pi-reflect

⭐ 59 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jo-inc/pi-reflect) · [官网](https://www.npmjs.com/package/@jo-inc/pi-reflect) · 组织维护

**为 pi coding agent 迭代改进行为文件的工具**

pi 编码代理的扩展插件：用户定义目标行为文件（如 AGENTS.md、MEMORY.md、SOUL.md），工具每次运行收集会话转录、日志等证据，将实际行为与目标比较后由 LLM 生成针对性编辑，并带备份、模糊匹配跳过、删除量校验与 git 自动提交等安全检查。提供 /reflect-stats 统计纠正率趋势与规则反复编辑情况，支持 cron 等定时调度。需 pi 及已配置的 LLM API key，每次运行一次 LLM 调用（约 $0.05–0.15）。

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

- 读取会话转录与参考材料，对行为 markdown 文件做针对性编辑
- 编辑带安全检查：备份、跳过模糊匹配、拒绝大额删除、git 自动提交
- /reflect-stats 跟踪纠正率与规则反复编辑（recidivism）指标
- transcripts/context 两类输入通道支持 files、command、url 三种来源

## 适用场景

- 让编码代理从会话纠正中吸收规则，减少重复纠正
- 从对话中沉淀长期记忆并清理过期条目
- 定时运行使人格/身份文件随交互逐步收敛

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L8: Iterative self-improvement for pi coding agents.
> L22: Requires pi with an LLM API key configured. Each run makes one LLM call (~$0.05–0.15 with Sonnet).
> L40: 2. Sends the evidence + the target file + a prompt describing the desired end state to an LLM

## 星数曲线

```mermaid
xychart-beta
    title "jo-inc/pi-reflect 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 55 --> 61
    line [56, 58, 59, 60, 59, 59]
```

2026-11-26 56 → 2026-12-25 59（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a6f2ebb14f99` · [字段定义](../../DATASET.md)*
