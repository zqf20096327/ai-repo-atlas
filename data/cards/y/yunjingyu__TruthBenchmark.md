# yunjingyu/TruthBenchmark

⭐ 45 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/yunjingyu/TruthBenchmark) · 个人维护

**在 200 道题上对比 LLM 答案、准确率、token 与延迟的桌面评测工具**

Windows x64 桌面应用（Tauri 构建），通过 OpenAI 兼容 API 连接服务器，在固定的 Truth 200 题集（50 AIME 数学、50 LiveCodeBench 编码、50 GPQA Diamond 科学、50 IFEval 指令遵循）上运行对比，记录答案、准确率、token 用量与 time-to-first-token 等指标；支持 Quick/Standard/Custom 评分模式、答题进度实时查看与中断续跑，可将选中题目渲染为 1080p MP4 分享。题集下载后本地校验，项目记录保存在本地 PC。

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

- 内置 Truth 200 题集：AIME/LiveCodeBench/GPQA Diamond/IFEval 各 50 题
- 记录答案、准确率、token 用量与 TTFT/prefill/decode 速率
- 导出 1080p MP4 对比视频（英/韩文）
- 单 GPU 场景下切换模型并排查看记录，多服务器可并行

## 适用场景

- 对比自建服务器上不同模型或量化版本在同一题集上的表现
- 逐题查看模型分歧点与评分证据
- 导出视频向他人分享对比结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6:  Compare model answers, accuracy and token usage on the same questions.
> L40: 3. Open **Connect & run**. Enter your OpenAI-compatible server's base URL (for example `http://127.0.0.1:8080/v1`) 

## 星数曲线

```mermaid
xychart-beta
    title "yunjingyu/TruthBenchmark 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 17 --> 47
    line [19, 28, 45]
```

2026-12-21 19 → 2026-12-23 45（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `404d7317840b` · [字段定义](../../DATASET.md)*
