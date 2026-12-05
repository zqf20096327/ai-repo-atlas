# ashwinsreedhar28/dissident

⭐ 3 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ashwinsreedhar28/dissident) · [官网](https://huggingface.co/collections/ashwin-sreedhar/dissident-v2-verified-bf16-abliterated-checkpoints-6b0f0cb8c6e154c27bd41767) · 个人维护

**bf16 拒绝方向消融与本地安全评测的复现工具**

Python 包（MIT，前身 persona-lab），在 bf16 下对 dense、hybrid-attention、post-RMSNorm 与 MoE 模型提取拒绝方向并投影残差流，生成 abliteration 检查点。原始权重经哈希校验且不被改动，导出检查点通过 SHA-256 张量检查、fresh-process 重载 diff、前向抑制率、held-out KL 等门槛，并用本地 Qwen3Guard-Gen-4B 做配对安全与能力保留评测（JailbreakBench、GSM8K、IFEval、MMLU-Pro 等）。面向 AI 安全与可解释性研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- bf16 拒绝方向提取，支持 dense/hybrid/post-RMSNorm/MoE 架构与 --layer-band 局域投影
- 检查点多重完整性门槛：SHA-256、0.0 重载 diff、KL≤0.10、机械抑制≤1%
- 配对统计评测套件（McNemar 检验、bootstrap CI），安全与能力/代码保留分表报告
- 内置 TUI 演示、doctor/plan 预检与 SKILL.md，供编码代理调用

## 适用场景

- 复现开源模型的拒绝方向消融并导出可校验的检查点
- 对编辑前后模型做配对的安全与能力保留评测
- 研究拒绝标记与语义拒绝的差异（Guard 语义审计）
- 让编码代理按 SKILL.md 自动执行转换/验证/评测流程

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: `dissident` (MIT; formerly `persona-lab`) extracts refusal directions and projects residual writers directly in bf1
> L85: `dissident` `v0.2.3` requires `Python >= 3.11`. Install the lightweight base package (`pip install dissident`; `num

## 星数曲线

```mermaid
xychart-beta
    title "ashwinsreedhar28/dissident 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0389a4fc4a95` · [字段定义](../../DATASET.md)*
