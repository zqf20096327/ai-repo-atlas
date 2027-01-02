# yunjingyu/TruthBenchmark

⭐ 71 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yunjingyu/TruthBenchmark) · 个人维护

**跨平台 LLM 基准测试桌面工具：对比模型答案、准确率、token 与延迟**

基于 Tauri 的基准测试应用，通过 OpenAI 兼容 API 对同一组 200 道题（AIME 数学、LiveCodeBench 编码、GPQA Diamond 科学、IFEval 指令）运行多个模型，比较答案、准确率、token 用量与延迟指标（TTFT、prefill/decode 速率）。提供世界排行榜按 OS/GPU/引擎筛选，Truth Challenge 150 设置 token 预算考察推理与等待时间的平衡，支持导出 1080p MP4 对比视频，成绩与项目记录保存在本地。提供 macOS（Apple Silicon/Intel）、Linux x64、Windows x64 安装包，连接任一 OpenAI 兼容服务器即可使用。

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
- 比较答案、准确率、token 用量与 TTFT/prefill/decode 延迟
- 世界排行榜按 OS、GPU、引擎、量化筛选
- 导出 1080p MP4 对比视频（英文/韩文）

## 适用场景

- 在本地或远程 OpenAI 兼容服务器上对比多个模型的答题准确率与速度
- 评估量化变体在自己硬件环境下的表现
- 用 token 预算受限的挑战题观察模型过度推理行为
- 生成 MP4 视频分享基准测试结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6:  Compare model answers, accuracy and token usage on the same questions.
> L69: All three platforms use the same grading rules. Connect to an OpenAI-compatible model server on this computer or an
> L111: 3. Open **Connect & run**. Enter your OpenAI-compatible server's base URL (for example `http://127.0.0.1:8080/v1`)

## 星数曲线

```mermaid
xychart-beta
    title "yunjingyu/TruthBenchmark 星数(近 10 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 14 --> 76
    line [19, 28, 45, 53, 58, 65, 67, 68, 71, 71]
```

2026-12-21 19 → 2027-01-02 71（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `91535298cb6e` · [字段定义](../../DATASET.md)*
