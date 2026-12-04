# john-rocky/apple-silicon-llm-bench

⭐ 78 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/john-rocky/apple-silicon-llm-bench) · [官网](https://john-rocky.github.io/) · 个人维护

**给 iOS/Mac 开发者在 Apple Silicon 上实测各端侧 LLM 运行时的基准数据集**

作者为选定可在 iOS 应用中交付的运行时而搭建的端侧 LLM 基准仓库，现已转为测量数据存档：在 iPhone 17 Pro、iPad、M4 Max 等设备上，以同一 harness 和同一模型对比 MLX Swift、llama.cpp、LiteRT-LM、Cactus、Core ML 与 Apple Core AI，记录解码速度、内存、热状态与 GSM8K 分数，每个数字附带量化方案、引擎版本与采集会话。提供 yardstick CLI（需 Xcode 27）与 iOS 测试应用两种采集方式，结果导出为 JSONL 并可通过 PR 贡献新行。2026-08-17 后的新测量转移到 edge-llm-bench 仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一模型与 harness 下对比 6 种端侧运行时（MLX、llama.cpp、LiteRT-LM、Cactus、Core ML、Core AI）
- 每个数字附带量化方案、引擎哈希与采集会话，结果追溯到 results/ 中的原始文件
- 含冷/热运行、持续负载降速与 GSM8K 准确率测量
- hybrid Mamba-2 模型（Nemotron-3 Nano、Granite-4.0-H、Falcon-H1）纳入测试

## 适用场景

- 为 iOS 端上部署 LLM 选择运行时和量化构建
- 查看各机型（iPhone 17 Pro、M4 Max 等）的实测速度与内存数据
- 按 CONTRIBUTING 流程贡献新设备/新模型/新运行时的基准行

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A neutral, reproducible benchmark for running local LLMs on Apple Silicon: iPhone, iPad and Mac. I built it to find 
> L29: Each `run` writes one JSONL file with the speed, memory and thermal numbers. This build includes MLX and LiteRT-LM.
> L84: 3. **A new runtime.** Add an adapter in `ios/BenchmarkApp/Sources/Runtimes/` following the `LLMRuntime` protocol.

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/apple-silicon-llm-bench 星数(近 8 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04"]
    y-axis "stars" 71 --> 79
    line [73, 72, 73, 74, 76, 77, 78, 78]
```

2026-11-01 73 → 2026-12-04 78（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `eaf1ef518958` · [字段定义](../../DATASET.md)*
