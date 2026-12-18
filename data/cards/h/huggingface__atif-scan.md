# huggingface/atif-scan

⭐ 58 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/huggingface/atif-scan) · 组织维护

**扫描 ATIF agent 轨迹的插件式检测与规则工具**

面向 agent 基准轨迹（ATIF 格式）的离线分析 CLI：静态读取 JavaScript/Python 工具程序与调度台账，执行完整性检查（成本、trial、token 记账）以及针对 benchmark awareness、reward hacking 等的确定性检查，输出评审候选报告（brief/detail/citation/browser）。核心为标准库 Python，不执行轨迹中的内容，仅在传入 --image-model 时调用模型；提供只读 MCP Server 供 judge 检查轨迹。定位为评审优先级而非作弊判定。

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

- 离线、标准库 Python 的确定性检测核心，不执行轨迹中的代码
- 检测器/规则与 allowances 分层：expected 发现不计分但不隐藏
- 支持从 Hugging Face bucket 或 Harbor 下载缓存输入，多进程并行扫描
- 生成 judge 提示词，默认引擎 fast-agent 可换任意 MCP 兼容 CLI agent

## 适用场景

- 审查 agent 基准跑分轨迹中值得人工复核的可疑行为
- 对 DeepSWE 等公开 trial 镜像做批量扫描与成本记账核对
- 通过 hunt/judge 提示词调优检测器与任务 allowances

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Plugin-style detectors and simple rules over ATIF agent trajectories. The analysis core
> L16:  - Cheap deterministic checks for benchmark awareness, reward hacking etc.
> L19:  - Generate prompts for judging/inspecting traces - read-only MCP Server provides safe access to benchmark traces.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/atif-scan 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-18"]
    y-axis "stars" 47 --> 58
    line [48, 49, 50, 51, 53, 54, 56, 57, 57]
```

2026-11-19 48 → 2026-12-18 57（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `dcd373162c03` · [字段定义](../../DATASET.md)*
