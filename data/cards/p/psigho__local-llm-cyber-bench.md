# psigho/local-llm-cyber-bench

⭐ 3 · HTML · MIT · 推送 2026-12-06 · [GitHub](https://github.com/psigho/local-llm-cyber-bench) · 个人维护

**给本地开源 LLM 做安全与通用能力评测的基准套件**

零依赖、确定性的本地 LLM 评测框架，包含 5 个套件共 58 项测试：网络安全选择题、AppSec/SOC 实操实验室、双用途拒答压力测试、通用 IQ 与 14 工具的多轮 agent 调用。评分不含 LLM judge，采用精确匹配、单元测试执行、FRR 等确定性判分；解码参数固定（temperature=0、seed=42）保证可复现。面向本地 LLM 构建者与道德黑客社区，通过 OpenAI 兼容端点对接任意本地推理服务器，附带 RTX 3090 基准排行榜与 PDF/HTML 报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 套件 58 项客观测试，零外部依赖，仅需 Python 3.10+ 标准库
- 确定性评分：无 LLM judge，精确匹配/单元测试/严格 schema 校验
- 固定解码参数（temperature=0、seed=42）保证结果可复现
- 保存完整原始输出、速度与峰值 VRAM 供审计

## 适用场景

- 在本机 GPU 上对比不同量化模型的安全与推理能力
- 评估模型对授权双用途安全问题的误拒率
- 测试模型的原生 tool-calling 与多轮 agent 行为

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L5: A **zero-dependency, 100% deterministic, zero-LLM-judge** benchmark harness for stress-testing local open-weight LLM
> L7: Works out of the box with **`llama.cpp` (`llama-server`)**, **Ollama**, **LM Studio**, **vLLM**, or any OpenAI-compa

## 星数曲线

```mermaid
xychart-beta
    title "psigho/local-llm-cyber-bench 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `d39d3fe936cd` · [字段定义](../../DATASET.md)*
