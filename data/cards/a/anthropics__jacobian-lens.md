# anthropics/jacobian-lens

⭐ 2,241 · Python · Apache-2.0 · 推送 2026-10-10 · [GitHub](https://github.com/anthropics/jacobian-lens) · 组织维护

**语言模型可解释性研究工具：用 Jacobian 透镜读出内部激活的词汇倾向**

论文《Verbalizable Representations Form a Global Workspace in Language Models》的配套参考实现。在开源权重 decoder transformer 上拟合 Jacobian lens：以文本语料上的平均输入–输出 Jacobian 作为线性传输算子，把任意层、任意位置的残差流向量映射到末层基，再用模型自身的 unembedding 解码为按词表排序的 token 列表；并提供层×位置的交互式切片可视化。示例使用 Qwen，其他 HuggingFace decoder 可适配。以 pip 源码安装方式提供，附带端到端 notebook。仓库标注为参考实现，不再维护、不接受贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以平均输入–输出 Jacobian 实现层间线性传输并用模型自身 unembedding 解码
- 支持在自有模型与语料上拟合 lens，可用 JacobianLens.merge() 并行合并
- 交互式层×位置切片可视化（点击选格、rank 追踪图表与热图）
- 附带 walkthrough.ipynb 端到端笔记本

## 适用场景

- 检查语言模型中间层激活趋向输出哪些词
- 复现论文中的全局工作空间可解释性分析
- 对自有 HuggingFace decoder 拟合并应用 Jacobian lens

## 场景标签

 · 领域:AI 可解释性研究

## 证据(README 行号)

> L8: The Jacobian lens reads out what an internal activation is disposed to make the
> L24: This repo fits the lens on open-weights decoder transformers, applies it, and

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/jacobian-lens 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2114 --> 2252
    line [2125, 2133, 2137, 2145, 2149, 2152, 2159, 2178, 2185, 2189, 2191, 2193, 2195, 2196, 2203, 2213, 2219, 2222, 2224, 2225, 2229, 2231, 2235, 2236, 2238, 2241, 2241]
```

2026-11-08 2,125 → 2026-12-08 2,241（+116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-21 · 置信度 high · 依据 README sha `dfb576b5a435` · [字段定义](../../DATASET.md)*
