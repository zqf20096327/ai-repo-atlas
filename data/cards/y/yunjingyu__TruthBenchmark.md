# yunjingyu/TruthBenchmark

⭐ 67 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/yunjingyu/TruthBenchmark) · 个人维护

**跨模型 LLM 基准对比桌面工具：200 题对比答案/准确率/延迟**

面向本地或远程 OpenAI 兼容服务器的基准对比桌面客户端，内置 Truth 200 题集（AIME 数学、LiveCodeBench 编码、GPQA Diamond 科学、IFEval 指令各 50 题）与 Truth Challenge 150（带 token 预算约束）。对比同一问题下各模型的答案、准确率、token 用量与 TTFT/解码速度，评分工具随题集一次性下载校验，项目记录保留在本地。支持连接单个服务器切换模型，或多服务器并行；可将所选题目导出为 1080p MP4（英/韩语），并参与社区排行提交。Windows x64 与 Linux x64 提供安装包，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Truth 200 题集：AIME/LiveCodeBench/GPQA Diamond/IFEval 各 50 题
- 对比答案、准确率、token 用量、TTFT 与解码速度
- Truth Challenge 150 按 token 预算约束考察推理开销
- 所选题目导出为 1080p MP4（英语/韩语），支持社区排行

## 适用场景

- 对比量化版/不同推理配置模型在同一题集上的表现
- 提交或检索社区基准排行结果
- 观察模型在 token 预算内推理与最终答案的分配行为

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L77: 3. Open **Connect & run**. Enter your OpenAI-compatible server's base URL (for example `http://127.0.0.1:8080/v1`) 
> L82: 50 AIME math problems, 50 LiveCodeBench coding tasks, 50 GPQA Diamond science questions and 50 IFEval instructions

## 星数曲线

```mermaid
xychart-beta
    title "yunjingyu/TruthBenchmark 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 15 --> 71
    line [19, 28, 45, 53, 58, 65, 67]
```

2026-12-21 19 → 2026-12-27 67（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e6ca719d8a50` · [字段定义](../../DATASET.md)*
