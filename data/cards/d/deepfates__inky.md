# deepfates/inky

⭐ 70 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/deepfates/inky) · 个人维护

**Apple Silicon 上的本地分支式写作应用：用基座模型续写**

面向基座语言模型的本地写作应用，为 Thinking Machines 的 Inkling-2-Mini-Base 构建：一次生成多个平行续写分支，点击任意词分叉历史，把草稿以树状结构导航，并可实时查看温度、Min-P、循环层数等参数下的候选词重排。默认本地 MLX 运行，数据存于本地 SQLite，可导出 Markdown/JSON；非 Apple Silicon 平台通过 OpenAI 兼容 /v1/completions 接口连接 llama-server/vLLM 等后端。循环控制仅对支持 loop-pass 的模型开放。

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

- 一次生成 4 条平行续写分支，点击任意已生成词查看候选概率并分叉
- 针对 3× 循环模型可视化逐轮不确定性变化，支持 1–4 passes 对比
- 本地运行：默认无 API key、数据存 SQLite，支持 iPad/手机经局域网或 Tailscale 访问
- Inspect 视图实时调节 Temperature/Min-P/Passes 并观察候选词重排

## 适用场景

- 在 Mac 上用基座模型做分支式创意写作
- 研究基座模型逐 token 的概率分布与循环层数对输出选择的影响
- 在 iPad 或手机上通过本地网络接入 Mac 上运行的模型写作

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **Write with a base model, not a chatbot.**
> L5: Inky is a fast, local branching writing app for base language models—built first for Thinking Machines Lab's `Inklin
> L7: Instead of chatting back and forth with an assistant, you write a few lines, generate several continuations at once,

## 星数曲线

```mermaid
xychart-beta
    title "deepfates/inky 星数(近 10 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-26", "2026-12-29"]
    y-axis "stars" 15 --> 75
    line [20, 48, 56, 61, 63, 65, 66, 69, 70, 70]
```

2026-12-13 20 → 2026-12-29 70（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7152e423444e` · [字段定义](../../DATASET.md)*
