# jordan-gibbs/prosode

⭐ 93 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/jordan-gibbs/prosode) · [官网](https://prosode.dev) · 个人维护

**为编码代理训练私有写作风格 LoRA 并经 MCP 输出改写**

从 20-200 条真实写作样本出发，先经 Zero-Orphan Cleanroom 过滤，抽取无损事实要点，在 pre-RLHF 的 Qwen/Qwen3.5-9B-Base 权重上训练 LoRA 适配器（r=32, alpha=64）；推理时经 vLLM 或 PEFT 采样 K=6 候选，用 cross-encoder/nli-deberta-v3-small 做 NLI 重排与锚点校验，再通过 MCP 供编码代理调用。README 声称端到端约 8-16 秒延迟。托管服务首配免费，后续按声音与 token 计费；自托管需 Python 3.10+ 与 CUDA GPU。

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

- 在 H100/H200 上约 3 分钟完成 20-200 样本的风格 LoRA 训练
- 推理时 NLI 语义事实重排与精确锚点校验
- 提供 SKILL.md/AGENTS.md/CLAUDE.md 等文件，由编码代理驱动完整设置流程
- 托管 MCP（Streamable HTTP + Browser OAuth 2.1）与自托管两条路径

## 适用场景

- 让 Claude Code/Cursor 等代理的输出用我的写作口吻
- 代理起草时保留事实与链接，风格由微调模型渲染
- 在自有 GPU 上训练并本地托管个人 voice 适配器

## 场景标签

`AI 写作` `微调` · 领域:内容生成

## 证据(README 行号)

> L14: Prosode trains private voice LoRA adapters on pure pre-RLHF `Qwen/Qwen3.5-9B-Base` weights from 20 to 200 real writ
> L49: We train a LoRA adapter (`r=32`, `alpha=64`) on pure pre-RLHF `Qwen/Qwen3.5-9B-Base` weights. At inference time, `e
> L77: Requires Python 3.10+ and a CUDA GPU (24GB+ VRAM recommended for `Qwen/Qwen3.5-9B-Base` bf16 training and serving).

## 星数曲线

```mermaid
xychart-beta
    title "jordan-gibbs/prosode 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 69 --> 95
    line [71, 75, 74, 88, 93]
```

2026-12-13 71 → 2026-12-17 93（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `76b30f8d77ee` · [字段定义](../../DATASET.md)*
