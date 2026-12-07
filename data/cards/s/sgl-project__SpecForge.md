# sgl-project/SpecForge

⭐ 1,308 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/sgl-project/SpecForge) · [官网](https://docs.sglang.ai/SpecForge/) · 组织维护

**为 SGLang 训练投机解码模型的开源框架**

SGLang 团队推出的生态项目：通过统一命令行入口 specforge train 训练投机解码（speculative decoding）草稿模型，训练后可直接迁移到 SGLang 推理框架。支持 EAGLE3、P-EAGLE、DFlash、Domino 等 9 种方法，覆盖在线/离线、聚合/分离式训练拓扑（数据、张量、序列并行）。面向需要加速 LLM 推理的工程团队，配套提供 SpecBundle 生产级草稿模型集合，训练配置不支持的组合会在校验阶段被拒绝。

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

- 9 种投机解码方法统一训练入口（EAGLE3/P-EAGLE/DFlash/DMTP/Domino 等）
- 支持在线与离线、聚合与分离式训练，含数据/张量/序列并行拓扑
- 训练产物直接兼容 SGLang，无需额外移植
- SpecBundle 提供生产级草稿模型集合

## 适用场景

- 为 SGLang 服务训练加速推理的草稿模型
- 以分离式拓扑在线训练草稿模型
- 获取并部署社区发布的投机解码检查点

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L13: SpecForge is an ecosystem project developed by the SGLang team. It is a framework for training speculative decoding
> L17: - regularly maintained by the SpecForge team: the code is runnable out-of-the-box
> L30: specforge train --config examples/configs/online/disaggregated/external/qwen3-8b-eagle3.yaml

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/SpecForge 星数(近 22 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1233 --> 1314
    line [1239, 1273, 1279, 1281, 1282, 1283, 1285, 1288, 1289, 1290, 1291, 1290, 1295, 1299, 1300, 1301, 1302, 1304, 1305, 1307, 1308, 1308]
```

2026-11-07 1,239 → 2026-12-07 1,308（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `65254cf582e5` · [字段定义](../../DATASET.md)*
