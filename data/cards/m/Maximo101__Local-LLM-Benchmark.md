# Maximo101/Local-LLM-Benchmark

⭐ 3 · HTML · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Maximo101/Local-LLM-Benchmark) · 个人维护

**本地 LLM 自动基准测试套件：测速、显存功耗与准确率**

针对本地部署 LLM 的自动化基准测试套件：在真实负载下测量生成速度、prefill 速度、加载时间、KV 缓存效率，并经 NVML/RAPL 采集 GPU 功耗、显存、温度与 CPU 功耗，推算每 token 能耗与电费；随后运行 MMLU-Pro、GSM8K、MATH-500、HumanEval、MBPP 等数据集评测及长上下文检索与工具调用测试，输出自包含交互式仪表盘。通过置信度门控漏斗与结果缓存缩短评测时间，评测配置文件控制统计误差范围。面向在自有硬件上选型与对比本地模型的使用者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 真实负载遥测：GPU 功耗/显存/温度经 NVML 读取，CPU 功耗来自 RAPL
- 置信度门控漏斗策略，宣称节省 40–50% 评测计算时间
- 结果缓存与 Sanity Check % 复测机制检测缓存漂移
- 生成代码在隔离 Docker 沙箱中执行评分

## 适用场景

- 在自有 GPU 上对比多个本地模型的推理速度与能效
- 用 MMLU-Pro/GSM8K 等数据集评测本地模型准确率
- 评估模型在长上下文与工具调用场景下的表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: An automated, real-load benchmark for LLMs tested on llama-swap, this benchmark suite works out-of-the-box with any 
> L13: After the speed tests it runs dataset evaluations that grade knowledge, math, coding, tool calling and long-context
> L75: ## 🔌 Universal Compatibility (OpenAI API Standard)

## 星数曲线

```mermaid
xychart-beta
    title "Maximo101/Local-LLM-Benchmark 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `682d53ea31d5` · [字段定义](../../DATASET.md)*
