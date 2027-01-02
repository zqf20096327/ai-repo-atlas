# crit-labs/crit-hub

⭐ 17 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/crit-labs/crit-hub) · [官网](https://crit-hub.dev) · 组织维护

**定制推理引擎的注册表：按 GPU 和模型查找现成引擎**

crit-hub 是一个推理引擎注册表，收录来自个人仓库、fork 与论坛帖的定制推理引擎，按 GPU 与目标模型组织，每个引擎存放在 engines/<owner>/<engine>/ 下，由 card.yaml 渲染 README，固定源码提交与确切 checkpoint，并以统一的六项指标（decode、prefill、首 token 时间、perplexity、KL 散度、上下文）开头，注明证据、已知限制与贡献者仓库。面向需要为特定硬件与 LLM 寻找推理引擎的开发者，也可供 agent 通过 card.yaml 读取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 GPU 和模型组织的推理引擎注册表，每引擎一张 card.yaml
- 统一六项指标（decode/prefill/TTFT/perplexity/KL/上下文）与证据声明
- 每个引擎固定源码 commit 与 SHA-256 checkpoint，标注 crit 构建或第三方未审核
- card.yaml 以机器可读形式提供，可交给 coding agent 使用

## 适用场景

- 为自己的 GPU 与目标模型查找是否已有现成推理引擎
- 以现有引擎为起点移植到其他 GPU 或适配相近模型
- 让 coding agent 按提示词自动查找、构建并运行匹配的引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: **`crit-hub` is a registry of bespoke inference engines, organized by GPU and model,
> L29: > It is a registry, not a scoreboard: several designs can sit side by side for the same GPU

## 星数曲线

```mermaid
xychart-beta
    title "crit-labs/crit-hub 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-09", "2027-01-02"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-03 16 → 2027-01-02 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1107c73c6bae` · [字段定义](../../DATASET.md)*
