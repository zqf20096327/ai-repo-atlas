# vahana-ai/Vahana

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/vahana-ai/Vahana) · [官网](https://pypi.org/project/vahana/) · 组织维护

**小显存 GPU 上运行超显存 MoE 大模型并可逐位验证结果的推理引擎**

面向 MoE 架构语言模型的本地推理引擎：GPU 运行 attention、路由与常用专家缓存，其余专家经精确 CPU kernel 从 RAM 读取或从磁盘流式加载，从而在 4 GB 笔记本 GPU 上运行 Qwen3-30B 等 30B 级模型。核心机制是跨 CPU/GPU/平台的逐位一致输出，并生成包含 token id、权重指纹与各步 logits SHA-256 摘要的 receipt，可由 vahana verify 在任意机器重算校验。仅支持 MoE 模型；在无 GPU 的纯 CPU 机器上解码慢于 llama.cpp；当前版本为 1.5 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPU+CPU 混合执行：GPU 跑 attention/路由，其余专家经精确 CPU kernel 从 RAM 或磁盘流式加载
- 跨机器逐位一致输出与 receipt 校验（vahana verify），receipt 为开放规范 vahana-receipt/1
- vahana serve 提供 OpenAI 兼容 API，支持连续批处理且每请求输出与其单独运行逐位相同
- vahana canary 硬件自检与 pytest vahana_snapshot 应用快照测试

## 适用场景

- 在 4 GB 显存的笔记本 GPU 上运行 Qwen3-30B 等 30B 级 MoE 模型
- 对模型回答做逐位可复现的校验与审计
- 为 LLM 应用在免费 CPU CI runner 上做逐位快照测试
- 为 RL 训练与评测获取跨机器一致的精确 logprobs

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: Vahana (Sanskrit: *carrier*) runs Mixture-of-Experts language models on the hardware you have, from an H100 server 
> L26: > **Status: 1.5 (beta).** The exactness guarantee is stable and validated on real checkpoints up to DeepSeek-V2 236
> L65: The server speaks the OpenAI API:

## 星数曲线

```mermaid
xychart-beta
    title "vahana-ai/Vahana 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-03 3 → 2026-12-25 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `9c3883c71133` · [字段定义](../../DATASET.md)*
