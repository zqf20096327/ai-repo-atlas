# akshitsrivastava04/NeuroLens

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/akshitsrivastava04/NeuroLens) · 个人维护

**面向 HF 解码器模型的可解释性研究工具：图重写方式做观测与干预**

一个针对 decoder-only Hugging Face 模型的机制可解释性研究工具（harness）：不用 Python forward hooks，而是经 torch.export 捕获模型计算图后直接重写图，将读取、写入与梯度请求编入程序本身。提供激活缓存、激活/消融干预、steering、归因梯度（AtP/EAP/gradient×input/Jacobian）与 logit/tuned/J-lens 等方法，内置因果校验（消融后重测），steering 方向可导出为 vLLM-Hook 配置格式。经 pip 安装，CPU 可运行全部功能，Jacobian 方法建议 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 图重写替代 forward hooks，可在 torch.compile(fullgraph=True) 下运行，新增干预数据无需重新编译
- 支持激活缓存、patching、消融、steering、归因梯度与多种 lens 方法
- 内置因果校验：结论可消融后复测
- steering 方向导出 vLLM-Hook 配置，token 级一致复现

## 适用场景

- 对 Hugging Face 语言的解码器模型做激活读取与干预实验
- 运行归因方法（AtP/EAP/gradient×input/Jacobian）分析模型内部计算
- 将研究中发现的 steering 方向部署到 vLLM-Hook 推理服务
- 为已有 hooks 的可解释性实验寻找编译兼容的替代实现路径

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: NeuroLens is a research harness for mechanistic interpretability of decoder-only
> L9: `torch.export` and **rewrites the graph**: every read, write and gradient you ask for
> L28: - **Export to serving.** Steering directions export to vLLM-Hook's

## 星数曲线

```mermaid
xychart-beta
    title "akshitsrivastava04/NeuroLens 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-07 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d9f92acb276c` · [字段定义](../../DATASET.md)*
