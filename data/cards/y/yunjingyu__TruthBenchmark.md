# yunjingyu/TruthBenchmark

⭐ 58 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yunjingyu/TruthBenchmark) · 个人维护

**Windows/Linux 桌面 LLM 基准测试工具：200 题对比准确率与延迟**

Tauri 桌面应用，通过 OpenAI 兼容 API 对同一组 200 道题（AIME 数学、LiveCodeBench 编码、GPQA Diamond 科学、IFEval 指令）运行多个模型，对比答案、准确率、token 用量与延迟指标，并可将对比导出为 1080p MP4 视频。支持 Quick/Standard/Custom 评分模式、推理环境快照记录、GitHub Gist 发布与社区世界排名（含量化/引擎/并发维度）。仅支持 Windows x64 与 Linux x64，可连接本地或远程 OpenAI 兼容服务器。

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

- 内置 Truth 200 题集（AIME/LiveCodeBench/GPQA/IFEval 各 50 题）与 Truth Challenge 150 题集
- 连接任意 OpenAI 兼容服务器端点进行基准对比
- 导出 1080p MP4 对比视频，支持英语/韩语
- 社区世界排名：按准确率、速度、token、大小排序，支持发布与撤回

## 适用场景

- 量化前后模型在同一题集上的准确率与解码速度对比
- 测试自建 OpenAI 兼容服务的吞吐与首 token 延迟
- 将模型对比结果导出视频分享给团队

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6:  Compare model answers, accuracy and token usage on the same questions.
> L111: 3. Open **Connect & run**. Enter your OpenAI-compatible server's base URL (for example `http://127.0.0.1:8080/v1`)

## 星数曲线

```mermaid
xychart-beta
    title "yunjingyu/TruthBenchmark 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 16 --> 61
    line [19, 28, 45, 53, 58]
```

2026-12-21 19 → 2026-12-25 58（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6e4904029358` · [字段定义](../../DATASET.md)*
