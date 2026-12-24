# yunjingyu/TruthBenchmark

⭐ 53 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/yunjingyu/TruthBenchmark) · 个人维护

**本地桌面 LLM 基准测试工具：同一题集对比答案、准确率与延迟**

Tauri 桌面应用（Windows/Linux x64），通过 OpenAI 兼容 API 对同一 200 题集合（Truth 200：AIME 数学、LiveCodeBench 编码、GPQA Diamond 科学、IFEval 指令）运行多个模型的答案对比，统计准确率、token 用量、首 token 延迟与解码速率；另含 Truth Challenge 150（工具调用、情境推理、指令遵循、编码）。支持 Quick/Standard/Custom 评分模式、社区世界排行榜的发布/撤回（经 GitHub Gist）、将对比导出为 1080p MP4。数据留在本地，答案默认不公开。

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

- Truth 200 题集：50 AIME + 50 LiveCodeBench + 50 GPQA Diamond + 50 IFEval
- 对比准确率、token 用量、首 token 时间与 prefill/decode 速率
- 选定的对比可导出为 1080p MP4（英/韩语）
- 经 GitHub 连接向世界排行榜发布或撤回运行结果

## 适用场景

- 在本地 OpenAI 兼容服务器上对比多个模型的 200 题准确率
- 对比同一模型不同量化版本的速度与准确率
- 生成视频分享模型对比结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6:  Compare model answers, accuracy and token usage on the same questions.
> L72: 3. Open **Connect & run**. Enter your OpenAI-compatible server's base URL (for example `http://127.0.0.1:8080/v1`) 

## 星数曲线

```mermaid
xychart-beta
    title "yunjingyu/TruthBenchmark 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 16 --> 56
    line [19, 28, 45, 53]
```

2026-12-21 19 → 2026-12-24 53（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2fc3739fa157` · [字段定义](../../DATASET.md)*
