# codelion/pts

⭐ 169 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/codelion/pts) · 个人维护

**定位 LLM 推理中关键 token/句/潜概念的研究工具包**

Python 工具包，在 latent、token、sentence 三个尺度上搜索改变模型解题概率的事件，统一打分公式 event_importance 并链接成图。命令覆盖搜索、J-lens 校准、事件链接、导出（dpo/pivotal_tokens/reasoning_patterns 等）、Hugging Face 上传、转向向量构建与应用，以及带按请求转向的 OpenAI 兼容服务（MLX/PyTorch 双后端）。面向机制可解释性研究者；README 注明结果为观察性而非因果性，latent 部分未对照论文作者结果验证。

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

- 三尺度事件搜索（latent/token/sentence）共享 event_importance 打分与统一事件图
- 可导出 DPO 对、reasoning_patterns 等格式并推送到 Hugging Face
- 转向向量在 MLX 与 PyTorch 后端残差流同一注入点结果一致
- import pts 不加载 torch/transformers，模型代码按需加载

## 适用场景

- 定位模型推理中翻转成功概率的关键 token 与推理句
- 从关键事件导出 DPO 训练数据
- 在标注行为评测上构建并验证转向向量
- 用可视化器查看已发布的结果

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: PTS is a Python toolkit for finding where a language model's reasoning changes its chance of solving a task. It anal
> L114: |`pts export --format …`|`causal_events`, `metatokens`, `pivotal_tokens`, `thought_anchors`, `dpo`, `reasoning_pat
> L118: |`pts serve`|OpenAI-compatible server with per-request steering (MLX or PyTorch)|

## 星数曲线

```mermaid
xychart-beta
    title "codelion/pts 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-30", "2026-12-17"]
    y-axis "stars" 164 --> 170
    line [165, 166, 168, 169, 169]
```

2026-11-18 165 → 2026-12-17 169（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `25bd65982a2e` · [字段定义](../../DATASET.md)*
