# Megla123/Scream-P100

⭐ 240 · Cuda · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Megla123/Scream-P100) · 个人维护

**在两块退役 Tesla P100 上运行大型 MoE 模型的本地推理引擎集**

面向拥有旧款数据中心 GPU 的本地推理爱好者，提供七个自研或移植的推理引擎，在 2× Tesla P100 16GB（及 M40/P40/P5000/K6000/MI25）上运行 Qwen、Mistral、DeepSeek、Hy4.1 flash 等 9 个大模型。机制包括专家权重分层驻留 RAM/SSD、多 token 草稿推测、可选读长 prompt 时提功率、与 llama.cpp 或 NumPy 参考实现对比的 KL 散度精度验证。提供 OpenAI 兼容 API、工具调用与图片输入（DeepSeek 两款除外），测试版引擎标注为 test build。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七个引擎（strata-split-2 移植 + 六个自研）适配 9 个模型
- Qwen4-35B-A3B 写 250 tok/s、读 2,067 tok/s，支持四路并发
- OpenAI 兼容 API，支持工具调用与图片，上下文最高 1M token
- tune/check.py、tune/tune.py、bench/bench.py 提供调参与基准工具

## 适用场景

- 用两块退役 Tesla P100 组建本地 LLM 推理服务器
- 在家用旧卡上跑 200B+ 级别 MoE 模型写代码
- 为特定 GPU 型号寻找带调优开关的推理引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Big MoE and dense models on two retired Tesla P100s. Loud fans, fast tokens.**
> L14: API: OpenAI-compatible
> L23: - 🧠 **Nine big models on two retired Tesla P100 16 GB (2016), on seven engines built for them.**

## 星数曲线

```mermaid
xychart-beta
    title "Megla123/Scream-P100 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 16 --> 260
    line [36, 37, 39, 47, 67, 85, 97, 105, 109, 114, 116, 118, 124, 134, 138, 141, 143, 149, 153, 162, 168, 176, 189, 196, 227, 240, 240]
```

2026-12-03 36 → 2027-01-02 240（+204）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5d5d755872d7` · [字段定义](../../DATASET.md)*
