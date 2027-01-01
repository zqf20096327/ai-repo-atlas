# yunjingyu/TruthBenchmark

⭐ 71 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yunjingyu/TruthBenchmark) · 个人维护

**在本地 OpenAI 兼容服务器上对比 LLM 准确率/延迟的桌面基准工具**

Tauri 桌面应用，对同一套 200 题问题集（AIME 数学、LiveCodeBench 编码、GPQA Diamond 科学、IFEval 指令）运行多个模型，记录回答、准确率、token 用量、首 token 延迟等指标，并可将对比渲染为 1080p MP4。用户自备 OpenAI 兼容服务器（填 base URL 与 model ID），单 GPU 切换模型即可对比，也支持多服务器并行。提供 Windows/macOS/Linux 安装包，社区结果可按模型与量化等级排名。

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

- Truth 200 问题集：AIME/LiveCodeBench/GPQA Diamond/IFEval 各 50 题
- 对接任意 OpenAI 兼容服务器 URL，记录 TTFT、prefill/decode 速率
- Truth Challenge 150 用 token 预算约束衡量推理与等待时间的平衡
- 导出 1080p MP4 对比视频（英文/韩文）

## 适用场景

- 在本机量化模型间比较同一问题集上的准确率与生成速度
- 观察模型在 token 预算限制下的过度推理行为
- 查阅社区按模型/量化分类的基准排名

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6:  Compare model answers, accuracy and token usage on the same questions.
> L86: 3. Open **Connect & run**. Enter your OpenAI-compatible server's base URL (for example `http://127.0.0.1:8080/v1`) 
> L91: 50 AIME math problems, 50 LiveCodeBench coding tasks, 50 GPQA Diamond science questions and 50 IFEval instructions

## 星数曲线

```mermaid
xychart-beta
    title "yunjingyu/TruthBenchmark 星数(近 10 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 14 --> 76
    line [19, 28, 45, 53, 58, 65, 67, 68, 71, 71]
```

2026-12-21 19 → 2027-01-01 71（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `63d0bc775386` · [字段定义](../../DATASET.md)*
