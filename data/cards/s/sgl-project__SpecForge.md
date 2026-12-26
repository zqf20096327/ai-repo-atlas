# sgl-project/SpecForge

⭐ 1,342 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/sgl-project/SpecForge) · [官网](https://docs.sglang.ai/SpecForge/) · 组织维护

**训练投机解码模型的框架，可移植到 SGLang 推理加速**

SGLang 团队生态项目，用于训练投机解码（speculative decoding）草稿模型，训练产物无需额外移植即可在 SGLang 服务框架中使用。支持 EAGLE3、P-EAGLE、DFlash、DMTP、Domino、DSpark 等多种方法，统一 `specforge train --config` 入口，支持在线/离线、聚合/非聚合训练拓扑及数据、张量、序列并行。附带 SpecBundle 预训练草稿模型集合（Hugging Face 发布）与性能仪表盘。README 未给出依赖安装步骤，入口为配置驱动的训练命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 typed 训练入口，配置文件指定方法/拓扑/在线归属
- 支持 EAGLE3、DFlash、DMTP、Domino、DSpark 等多种草稿模型训练方法
- 支持在线/离线 disaggregated 训练与数据/张量/序列并行拓扑
- SpecBundle 提供预训练草稿模型集合与性能仪表盘

## 适用场景

- 为 SGLang 推理服务训练并部署 EAGLE3 草稿模型
- 在多节点并行拓扑下进行非聚合投机解码模型训练
- 直接下载 SpecBundle 草稿模型配合 SGLang 加速推理

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L13: SpecForge is an ecosystem project developed by the SGLang team. It is a framework for training speculative decoding
> L41: |Method|Description|Example config|Optimization|
> L43: |**EAGLE3**|Feature-based autoregressive drafting|Online external / Offline colocated / Offline disaggregated|LK lo

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/SpecForge 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1291 --> 1346
    line [1295, 1299, 1300, 1301, 1302, 1304, 1305, 1307, 1308, 1312, 1316, 1318, 1320, 1323, 1329, 1330, 1332, 1333, 1334, 1335, 1338, 1340, 1341, 1342]
```

2026-11-27 1,295 → 2026-12-26 1,342（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `66fad736e29d` · [字段定义](../../DATASET.md)*
