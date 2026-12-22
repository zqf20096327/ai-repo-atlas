# huggingface/atif-scan

⭐ 60 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/huggingface/atif-scan) · 组织维护

**扫描 ATIF agent 轨迹、标记待复核异常的检测工具**

对 ATIF v1/v2 格式的 agent 轨迹做插件式检测与规则扫描：读取本地目录或 Hugging Face/Harbor 来源，静态解析工具调用与调度记录，执行完整性校验与基准意识、reward hacking 等确定性检查，输出 JSON 或文本报告。分析核心离线、纯标准库 Python，默认不调用任何模型（--image-model 除外），不执行轨迹中的内容。结论定位为复核候选而非裁定。提供 uvx 免克隆运行、只读 MCP Server 与证据浏览器。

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

- ATIF v1/v2 轨迹的完整性校验与确定性异常检测
- parity 模式对比两份轨迹录像的差异，不可读内容不静默通过
- 检测器/规则与 allowances 机制区分预期行为与待复核发现
- uvx 免克隆运行，核心离线且不执行轨迹内容

## 适用场景

- 复核 agent 在基准测试轨迹中的可疑行为
- 对比同一任务的两次轨迹录像是否一致
- 对大规模 agent 运行批次做并行扫描与缓存管理

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Plugin-style detectors and simple rules over ATIF v1 and v2 agent trajectories.
> L17:  - Cheap deterministic checks for benchmark awareness, reward hacking etc.
> L126: Components come in two flavours. **Detectors and rules** flag things worth reviewing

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c5b0529068c1` · [字段定义](../../DATASET.md)*
