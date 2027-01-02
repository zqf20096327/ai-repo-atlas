# Dingyi-Kang/V-Mem

⭐ 10 · Python · MIT · 推送 2026-08-04 · [GitHub](https://github.com/Dingyi-Kang/V-Mem) · [官网](https://arxiv.org/abs/2608.01543) · 个人维护

**面向 LLM agent 的多模态长期记忆检索模块（论文代码）**

论文 arXiv:2608.01543 的配套代码：面向用户与 LLM agent 的长对话历史，提供免图结构、免训练的多模态记忆构建与检索。机制上按查询与证据的模态路由检索，含共享轮次匹配、假设 caption 与富化锚点两条生成路径；记忆构建仅运行本地编码器，不消耗 LLM token。提供 build/run/score/ablation 脚本，基于 Mem-Gallery 与 LoCoMo 两个公开基准评测，MIT 许可，基准数据需另行下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免图结构、免训练，记忆构建 0 LLM token、秒级完成
- 按模态路由的 2×2 检索：假设 caption 与富化锚点路径
- 文本用 MiniLM+BM25，图像用 SigLIP 向量（本地 vLLM 服务）
- 复现脚本覆盖主结果、消融阶梯与统一评分格式

## 适用场景

- 为 LLM agent 的多模态长期对话记忆做检索
- 在 Mem-Gallery/LoCoMo 基准上复现论文结果
- 运行消融实验验证各检索路径贡献

## 场景标签

`Agent 记忆` `多模态` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L1: # V-Mem: Modality-Routed Retrieval for Long-Term Multimodal Agentic Memory
> L3: V-Mem is a **graph-free, training-free multimodal memory** for long conversational histories between users and LLM a
> L22: Because the conversation is kept rather than extracted, memory construction runs only local encoders: **0 LLM token

## 星数曲线

```mermaid
xychart-beta
    title "Dingyi-Kang/V-Mem 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f5153f98255f` · [字段定义](../../DATASET.md)*
