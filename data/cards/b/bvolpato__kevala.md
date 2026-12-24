# bvolpato/kevala

⭐ 10 · JavaScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/bvolpato/kevala) · [官网](https://bvolpato.github.io/kevala/) · 个人维护

**让网页在用户本地运行决策模型的 Rust/WASM 引擎**

kevala 是一个零依赖的 Rust 引擎，编译为 WebAssembly 并附带 WebGPU kernel，可在浏览器内运行 Laya、Kev、H2O-Lightning、SemIf、Gemma 等决策模型。用户输入文本或 JSON 与类型化问题（yes/no、choice、score），引擎对选项打分而非逐 token 生成回答。无模型服务器、无需 API key、数据不出页面。模型包从 Hugging Face 下载并缓存于浏览器；Kev-0.8B 与 Laya 支持浏览器内权重转换，较大模型需原生转换的 pack。网站预览选择器限制在 4B 及以下。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖 Rust 引擎编译为 WebAssembly，附 WebGPU kernel，一次 import 即用
- 对选项直接打分（noul/choice/score），不逐 token 生成，无 API key、数据不出标签页
- 模型包从 Hugging Face 下载并缓存于浏览器，Kev-0.8B/Laya 可在浏览器内转换原始权重
- 提供基准报告、延迟数据与 GPU kernel 级 profiling 工具（kevala.profile、bench.html）

## 适用场景

- 在网页中离线运行决策模型对文本问题打分
- 浏览器内的模型引导游戏（如 Tetris 落点评分演示）
- 不希望数据离开用户设备的分类/判定任务

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L19: You give it text or JSON and typed questions (`noul` for yes/no, `choice`, `score`), and it scores
> L24: The engine is Rust with zero dependencies, compiled to WebAssembly, plus WebGPU kernels written for

## 星数曲线

```mermaid
xychart-beta
    title "bvolpato/kevala 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 8 --> 11
    line [9, 10, 10]
```

2026-10-18 9 → 2026-12-24 10（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `d3ac83971848` · [字段定义](../../DATASET.md)*
