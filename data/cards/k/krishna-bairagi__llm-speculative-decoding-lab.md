# krishna-bairagi/llm-speculative-decoding-lab

⭐ 18 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/krishna-bairagi/llm-speculative-decoding-lab) · 个人维护

**为开发者提供的无损投机解码实现与加速基准实验库**

面向需要研究或验证 LLM 推理加速的开发者与科研人员，提供无损投机解码的 Python 库与基准套件：实现精确拒绝采样、树结构投机验证（Medusa/EAGLE/SpecInfer 风格）、分页前缀共享 KV-cache 回滚、自适应投机长度控制，并将解析加速模型与蒙特卡洛/端到端实测结果对比校验。核心运行在纯 NumPy 上，无需下载重型模型，PyTorch 适配器可选安装；提供 pytest/ruff 验证与基准 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无损拒绝采样与树结构验证（线性与多分支 SpecInfer 模式）
- 分页 KV-cache：前缀缓存、CoW 隔离、LRU 淘汰与精确回滚
- 解析加速公式 vs. 经验实测的加速比对比基准（含 CLI）
- 纯 NumPy 核心，零重型模型下载；PyTorch 适配器可选

## 适用场景

- 在不同 (alpha, gamma, c) 参数网格下验证投机解码加速比
- 复现 Leviathan 等人加速模型的解析结果与实测误差
- 研究 KV-cache 回滚与树注意力掩码的实现细节

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: A production-grade, mathematically exact Python library and benchmarking suite for **lossless LLM speculative decodi
> L28: |`specdecode/benchmark.py`|Closed-form Leviathan et al. speedup model vs. Monte Carlo rejection-sampling simulation

## 星数曲线

```mermaid
xychart-beta
    title "krishna-bairagi/llm-speculative-decoding-lab 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-30", "2027-01-01"]
    y-axis "stars" 17 --> 20
    line [18, 19, 18, 18]
```

2026-12-21 18 → 2027-01-01 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1f516fae19e8` · [字段定义](../../DATASET.md)*
