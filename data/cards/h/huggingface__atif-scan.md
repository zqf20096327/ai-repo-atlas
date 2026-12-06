# huggingface/atif-scan

⭐ 54 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/huggingface/atif-scan) · 组织维护

**扫描 ATIF agent 轨迹、给出审查候选的离线 CLI 审计工具**

以插件式检测器与规则静态分析 ATIF 格式的 agent 轨迹：读取本地目录、Hugging Face bucket 或 Harbor 来源，做完整性检查（成本、trial、token 记账），并对比基准感知、reward hacking 等做确定性检查。分析核心离线、仅用标准库 Python，不执行轨迹中的内容，默认不调用模型。输出为审查候选而非结论，附引用摘录、本地证据浏览器与只读 MCP Server；判定 prompt 生成默认走 fast-agent 引擎，可换任意支持 MCP 的 CLI agent。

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

- 离线、标准库 Python 的静态检测器与规则，默认不调用模型
- ATIF 完整性检查（成本、trial、token 记账）与确定性 hack 检查
- 发现项带掩码摘录引用，附 localhost 证据浏览器与只读 MCP Server
- uvx 直接运行已发布 CLI，输出文本或 JSON

## 适用场景

- 审查 agent 在基准任务轨迹中是否存在 reward hacking 或越权访问
- 批量扫描 Hugging Face/Harbor 上的运行记录并缓存增量重扫
- 生成 judge prompt 人工审读轨迹、调优检测器与豁免规则

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Plugin-style detectors and simple rules over ATIF agent trajectories. The analysis core
> L19:  - Generate prompts for judging/inspecting traces - read-only MCP Server provides safe access to benchmark traces.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/atif-scan 星数(近 14 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 13 --> 57
    line [16, 23, 25, 26, 40, 43, 45, 48, 49, 50, 51, 53, 54, 54]
```

2026-11-01 16 → 2026-12-06 54（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `ac3f7e350bb6` · [字段定义](../../DATASET.md)*
