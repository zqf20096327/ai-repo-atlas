# huggingface/atif-scan

⭐ 60 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/huggingface/atif-scan) · 组织维护

**扫描 ATIF 格式 agent 轨迹的检测与审计 CLI 工具**

针对 ATIF v1/v2 agent 轨迹的插件式检测器与规则扫描器：读取本地目录、Hugging Face 或 Harbor 源，静态分析工具调用程序与派发台账，执行完整性检查（成本、trial、token 记账），对基准感知、reward hacking 等做确定性检查，输出 brief/detail 报告与证据浏览器。分析核心离线、仅用标准库，不执行轨迹中的内容，除非显式传入 --image-model 才调用模型。发现仅作为人工复核候选而非结论。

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

- 离线确定性检测器，核心仅依赖标准库 Python 3.12+
- 支持本地/HF/Harbor 输入与私有镜像缓存，可并行扫描
- parity 命令对比两份录制，对不可读证据显式告警而非静默通过
- 只读 MCP Server 提供对基准轨迹的安全访问，judge 引擎可换任意 MCP CLI agent

## 适用场景

- 复核 agent 在基准评测中的轨迹，筛出值得人工审查的可疑行为
- 对比同一 trial 的两份录制是否一致（parity 检查）
- 为 hack hunts 生成 judge prompt 并将 judge 发现固化为检查规则

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Plugin-style detectors and simple rules over ATIF v1 and v2 agent trajectories.
> L17:  - Cheap deterministic checks for benchmark awareness, reward hacking etc.
> L115: The default engine is `fast-agent` but is easily switchable to any MCP capable

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/atif-scan 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 49 --> 61
    line [50, 51, 53, 54, 56, 57, 58, 59, 60, 60]
```

2026-11-23 50 → 2026-12-22 60（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7a41d338cdf0` · [字段定义](../../DATASET.md)*
