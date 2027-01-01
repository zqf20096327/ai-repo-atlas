# 19PINE-AI/programmable-kv

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/19PINE-AI/programmable-kv) · [官网](https://01.me/research/programmable-kv/) · 组织维护

**可编辑/可组合 KV Cache 的论文配套代码与实验系统**

对应论文 arXiv:2606.17107 的研究仓库：发现 prefill 时模型把字段条件结论写入下游 token 的 KV，据此将 KV cache 视为可编程对象，提供 editkv 可编辑 KV 模块（原地编辑 + erratum 追加）与技能 KV 移植组合机制，覆盖机制实验、组件级 circuit、在线服务与用户记忆应用等实验目录，附带结果记录 JSON、交互式配套网站与复现脚本。面向 LLM 推理/可解释性研究者，Python 3.9+ 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- editkv 模块：EditableContext 支持原地编辑与 erratum 追加
- 技能 KV 经 RoPE 重定位移植到任意上下文，TTFT O(L)
- results/ JSON 记录论文与网站全部数字的来源
- 跨四个模型族、MoE、量化与多模态图像 cache 验证

## 适用场景

- 复现论文中的 KV cache 机制与编辑实验
- 在 agent 前缀缓存场景中更新时间戳等字段而无需重算
- 研究 attention 头与 MLP 在缓存结论写入/读取中的作用

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L15: When an LLM agent reuses a cached prefill, changing a single token inside the reused
> L55: |`editkv/`|Core editable-KV module (`EditableContext`: in-place edit + erratum, with a per-edit diagnostic) — see `

## 星数曲线

```mermaid
xychart-beta
    title "19PINE-AI/programmable-kv 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-03 17 → 2027-01-01 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0e9416d1ac1c` · [字段定义](../../DATASET.md)*
