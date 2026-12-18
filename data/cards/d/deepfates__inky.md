# deepfates/inky

⭐ 65 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/deepfates/inky) · 个人维护

**Apple Silicon 本地分支式写作应用：用基座模型续写并探索多分支草稿**

面向 Apple Silicon Mac 的本地写作工具，围绕 Thinking Machines 的 Inkling-2-Mini-Base 基座模型构建。写作时一次生成 4 条并行续写分支，点击任意已生成词可查看候选词概率并从该处分叉，整篇草稿以树形结构导航。提供 Lookahead 候选预览、Inspect 概率树与 3× 循环层数对比等模型内部机制的可视化，6 套视觉主题，可经局域网或 Tailscale 从 iPad/手机访问。全部本地运行，无需 API key。要求 32GB+ 统一内存（模型约占 18–19 GB）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次生成 4 条并行续写分支，草稿以树形结构管理
- 点击任意词分叉历史，并查看候选词概率
- Inspect 视图展示概率树与 1×–4× 循环轮次对比
- 经 MLX 在 Apple Silicon 上本地运行，无 API key

## 适用场景

- 用基座模型做分支式创意写作与续写探索
- 在草稿的任意位置回溯并尝试不同续写方向
- 观察模型循环轮次对生成选择的影响

## 场景标签

`AI 写作` `推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Write with a base model, not a chatbot.**
> L7: Instead of chatting back and forth with an assistant, you write a few lines, generate several continuations at once,
> L51: - **Apple Silicon Mac** (M1/M2/M3/M4)

## 星数曲线

```mermaid
xychart-beta
    title "deepfates/inky 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 16 --> 69
    line [20, 48, 56, 61, 63, 65]
```

2026-12-13 20 → 2026-12-18 65（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `d76e36db854f` · [字段定义](../../DATASET.md)*
