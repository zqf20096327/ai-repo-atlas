# aktor-lab/weight-xray

⭐ 100 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/aktor-lab/weight-xray) · [官网](https://aktorlab.com) · 组织维护

**开源权重 LLM 的死神经元扫描与无损剪枝工具，无需下载完整分片**

面向开放权重 LLM 的 7 项扫描式健康检查与剪枝套件：通过 HTTP Range 流式读取权重（quick 模式 <30MB），检测死神经元、近零权重、MoE 路由异常、量化损坏等，输出 REPORT.md/JSON/HTML 报告；支持从本地 BF16/F16/F32 源权重执行剪枝并输出标准 HF safetensors 分片，配套 verify 与 diff 校验。CPU-only 运行，仅需 numpy 与 Python 3.10+，提供 3 值退出码与 GitHub Actions 门禁供 CI 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HTTP Range 流式扫描，无需下载完整权重分片、无需 GPU 与 torch
- 7-scan 健康套件覆盖死神经元、MoE 路由、量化损坏、norm gamma 等
- 剪枝输出可直接加载于 Hugging Face Transformers、vLLM、SGLang 等引擎
- 3 值退出码契约与 --fail-on 门禁，可嵌入 GitHub Actions CI

## 适用场景

- 发布前对模型 checkpoint 做量化与死权重健康审计
- 在 CI 中设置阈值门禁拦截劣化 checkpoint
- 从本地 BF16 权重剪除近零神经元并输出标准 safetensors

## 场景标签

`模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Deterministic 7-scan forensic health suite, dead-weight scanner, and lossless pruner for open-weight LLMs without 
> L41: CPU-only, supports **7 formats**: `BF16`, `F16`/`F32`, `FP8`, `MXFP4`/`NVFP4`, `GGUF` (single & split), `EXL3`, and
> L83: |`--layout uniform` (default)|**None (0 changes)**|Computes `global_uniform_width = max(layer_uniform_widths)`, upd

## 星数曲线

```mermaid
xychart-beta
    title "aktor-lab/weight-xray 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 90 --> 101
    line [91, 93, 94, 99, 100, 100]
```

2026-12-24 91 → 2027-01-02 100（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `596870c5f70b` · [字段定义](../../DATASET.md)*
