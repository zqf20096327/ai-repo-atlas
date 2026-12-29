# stdlogits/drowse

⭐ 18 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/stdlogits/drowse) · [官网](https://drowse.ai) · 个人维护

**LLM 机制可解释性研究工作台：激活转向与内部状态监控**

面向 HuggingFace transformers 的本地可解释性工作台：提供本地仪表盘、Python API 及兼容 OpenAI 与 Ollama 的服务端。核心机制包括从模型隐藏状态拟合概念流形/子空间、17 个内置概念探针、基于芯片的激活转向、Jacobian lens 双视角读取（R-lens/S-lens）以及逐 token 的内部监控。统一转向表达式可在 Python、YAML、OpenAI、Ollama 与原生 API 间复用。PyPI 分发名为 drowse.ai，支持 CUDA 可选加速，另提供 WebGPU 浏览器版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个内置概念探针（14 个双极轴 + 3 个单极概念），首次启动自动拟合
- 统一转向表达式格式，跨 Python/YAML/OpenAI/Ollama/原生 API 复用
- Jacobian lens：R-lens 读模型将说什么，S-lens 读它已读到什么，按深度加权
- 概念以流形或子空间形式提取，支持 LEACE 消融与 Mahalanobis 度量拟合

## 适用场景

- 研究 LLM 内部表示并按概念（如 deceptive、formal）转向模型输出
- 逐 token 检查神经元、注意力头与探针读数定位模型行为来源
- 通过兼容 OpenAI/Ollama 的接口将可解释性能力接入现有工作流

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: Drowse is a local workbench for mechanistic interpretability on large language
> L10: It comes with a local dashboard, along with a Python API, and a server compatible
> L120: Drowse comes with 17 concepts that are attached as probes by default: 14

## 星数曲线

```mermaid
xychart-beta
    title "stdlogits/drowse 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-18", "2026-12-22", "2026-12-28", "2026-12-29"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-11-30 15 → 2026-12-29 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1168863e8667` · [字段定义](../../DATASET.md)*
