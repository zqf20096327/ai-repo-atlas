# Kapilesh-T/jax-model-inference-benchmark

⭐ 3 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Kapilesh-T/jax-model-inference-benchmark) · [官网](https://kapilesh-t.github.io/jax-model-inference-benchmark/) · 个人维护

**CPU 推理基准测试库，附教学性对抗鲁棒性实验**

提供 NumPy/eager JAX/编译 JAX 三条路径的 CPU 推理基准：合成 float32 输入，与 float64 参考做正确性对比，同步计时并输出 JSON/CSV 报告，记录中位数、p95、IQR、吞吐与环境元数据。依赖以哈希校验 lockfile 固定，仅支持 Python 3.12、Linux x86_64。另含离线小规模 digits 分类器对抗鲁棒性实验（五种子训练与有界评测，scripts/repro.sh 复现）及仅绑定本地的 HTTP 演示服务。声明不含 GPU 加速结论。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- NumPy/eager JAX/JIT 三后端 CPU 计时对比与 float64 正确性校验
- 哈希校验 lockfile 与锁定的构建工具链，仅验证 Python 3.12
- bash scripts/repro.sh 复现五种子 digits 分类器对抗评测
- 本地 HTTP 演示仅绑定 loopback 并校验 Host 头

## 适用场景

- 在 CPU 环境复现 JAX 推理延迟与吞吐测量
- 教学场景演示对抗样本对小型分类器的影响
- 作为哈希锁定 Python 打包与 CI 冒烟测试的参考工程

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L3: An educational CPU inference benchmark plus an offline, small JAX digits classifier and bounded robustness experimen
> L23: Synthetic float32 inputs → NumPy / eager JAX / compiled JAX → float64 reference correctness comparison → synchroniz
> L35: python benchmark.py --batch 128 --width 256 --outputs 128 --repeats 200 --output results

## 星数曲线

```mermaid
xychart-beta
    title "Kapilesh-T/jax-model-inference-benchmark 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `b5930d6857ac` · [字段定义](../../DATASET.md)*
