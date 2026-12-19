# gvkhosla/pi-tinker

⭐ 25 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/gvkhosla/pi-tinker) · [官网](https://www.npmjs.com/package/pi-tinker) · 个人维护

**在 Pi 中微调开源模型的 Tinker 扩展包**

作为 Pi 编码代理的扩展包，读取 CSV/JSON/JSONL/Markdown 等数据，生成可编辑的 Python 训练与评估脚本，分阶段运行训练任务并对比检查点与原模型。底层使用 Tinker SDK 与 Tinker Cookbook，本身不是独立训练框架。按 demo/smoke/small/real 预算分级控制 API 调用，默认保守：demo 不调用 API，训练前需人工审查评估集，仅当检查点通过基线对比才扩大规模。需 Python 3.11+、Tinker SDK、PyTorch 与 Tinker Cookbook。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- demo 预算下完全本地准备数据与脚本，不调用 Tinker API
- 管理式 improve 流程：数据准备、SFT 训练、评估与部署片段生成
- 自动在多个推理强度值上测试并选择最优值用于训练与评估
- 支持 Claude Code、Codex、Cursor 等其他编码代理复用同一工作流

## 适用场景

- 用客服问答数据微调一个开源模型
- 在真实样本上评估并决定是否扩大训练规模
- 将过往 Pi 会话整理为经过审查的训练数据

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: Fine-tune models on Tinker from Pi.
> L7: pi-tinker prepares your data, writes editable Python, runs small training jobs, and compares the trained checkpoint 

## 星数曲线

```mermaid
xychart-beta
    title "gvkhosla/pi-tinker 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-20 25 → 2026-12-19 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `6624e3b9c833` · [字段定义](../../DATASET.md)*
