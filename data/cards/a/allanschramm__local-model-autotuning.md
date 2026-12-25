# allanschramm/local-model-autotuning

⭐ 27 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/allanschramm/local-model-autotuning) · [官网](https://ailocal.com.br/) · 个人维护

**本地 GGUF 模型运行时参数自动调优工具，附 SQLite 证据存档**

面向本地部署 GGUF 模型的用户，在固定 PPL 上限约束下对 llama.cpp 运行时参数进行有限搜索，以最大化 TPS 与配置上下文，保留 Pareto 前沿备选。协议以固定参考测量 PPL、在受监控服务器上测量 TPS；尝试记录与前沿结果写入 results.db（SQLite），证据与指纹存于 tuning-artifacts/，并提供只读 dashboard（python -m ui）。运行时与模型权重不随仓库提供，需自行准备预编译 llama.cpp 并配置环境变量；许可为 PolyForm Noncommercial，商用需另行授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PPL 上限约束下的有限参数搜索，保留 Pareto 前沿
- 尝试与前沿结果存入 SQLite（results.db），证据存于 tuning-artifacts/
- 只读 dashboard 本地启动于 127.0.0.1:18765
- 内置 E2E 验证脚本，使用模拟模型/硬件

## 适用场景

- 为本地 GGUF 模型寻找满足困惑度上限的高吞吐运行参数
- 留存调优尝试的历史证据以便复现与对比
- 通过 dashboard 查看调优结果而不改动 Baseline

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Otimize o runtime de um modelo GGUF para **TPS × contexto configurado**, sob um teto fixo de PPL. A Search é finita,
> L19: Provisione o runtime llama.cpp pré-compilado mais recente compatível com o modelo e defina `AUTORESEARCH_LLAMA_CPP_
> L29: Tentativas e fronteira ficam em `results.db`; evidências e Fingerprints ficam em `tuning-artifacts/`. Baseline e se

## 星数曲线

```mermaid
xychart-beta
    title "allanschramm/local-model-autotuning 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-26 27 → 2026-12-25 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e9021faf7fbd` · [字段定义](../../DATASET.md)*
