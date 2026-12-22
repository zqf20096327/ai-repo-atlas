# Alexander390370/mnn-pocket-0.3b-benchmark

⭐ 4 · JavaScript · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/Alexander390370/mnn-pocket-0.3b-benchmark) · 个人维护 · 中文 README

**端侧小模型 MNN-Pocket-0.3B 的 291 次调用实测评测报告**

对阿里 MNN-Pocket-0.3B 端侧模型的实测基准报告仓库：以 llama.cpp 为引擎，统一 temperature=0 跑 291 次调用，覆盖指令、分类、抽取、数学、逻辑、长上下文、并发等场景，并与 Qwen 系列 0.6B/1.5B/7B 三个量化档做 26 题同题横评。附手机端两种部署路线（PocketPal+GGUF、adb 侧载 MNN 格式）、一个零依赖 Node 代理 Web UI，以及逐条原始 JSON 数据与可复现脚本，结论按「放心用/有条件用/别用」分级列出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 291 次调用、5 轮压测，统一 temperature=0 每题跑 3 次
- 四档模型（0.3B/0.6B/1.5B/7B）26 题同引擎横评
- 全部原始结果以 JSON 文件存档，复现脚本零依赖纯 Node
- 记录手机端 MNN 格式与 GGUF 两条部署路线及踩坑过程

## 适用场景

- 选型端侧小模型前查看该尺寸档的能力边界
- 复现或扩展这套端侧模型评测流程
- 手机上部署 0.3B 模型时参考两种格式路线的差异

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: ### 我把阿里 MNN-Pocket-0.3B 扒光了测：291 次调用、4 轮压测、4 档横评
> L50: 四档同题同判，26 道题，统一 `temperature=0`，统一 llama.cpp 引擎。
> L353: |`data/stress-result.json`|通用能力 37 项逐条结果|

## 星数曲线

```mermaid
xychart-beta
    title "Alexander390370/mnn-pocket-0.3b-benchmark 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-22"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-22 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e87e47936356` · [字段定义](../../DATASET.md)*
