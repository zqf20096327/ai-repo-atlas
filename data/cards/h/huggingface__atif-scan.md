# huggingface/atif-scan

⭐ 61 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/huggingface/atif-scan) · 组织维护

**扫描 ATIF agent 轨迹的检测 CLI，标记需人工复核的异常**

面向 ATIF v1/v2 格式 agent 轨迹的插件式检测与规则扫描工具：可扫描本地目录、Hugging Face 桶或 Harbor 来源，静态读取 JavaScript/Python 工具程序与调用台账，执行 ATIF 完整性检查（成本、token 记账等），对 benchmark 感知、reward hacking 等做确定性检查。产出为复核候选而非判定，未上传运行轨迹中的内容，不调用模型除非显式传入 --image-model。通过 uvx 运行已发布 CLI，开发用 uv 管理，Python 3.12+。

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

- 插件式检测器与规则，输出复核候选而非结论
- atif-scan parity 离线对比两份轨迹记录并报告证据不完整情形
- 支持 hf:// 与 harbor:// 来源下载与缓存，增量重扫
- 提供只读 MCP Server 与 judge prompt 生成，默认引擎 fast-agent

## 适用场景

- 批量扫描 agent 基准试验轨迹，筛出需复核的异常行为
- 离线比对两份轨迹记录验证一致性
- 为评测轨迹准备 judge prompt 并测量检测器效果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Plugin-style detectors and simple rules over ATIF v1 and v2 agent trajectories.
> L121: The default engine is `fast-agent` but is easily switchable to any MCP capable

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/atif-scan 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 49 --> 62
    line [50, 51, 53, 54, 56, 57, 58, 59, 60, 61, 61]
```

2026-11-26 50 → 2026-12-25 61（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e7dfb96b6230` · [字段定义](../../DATASET.md)*
