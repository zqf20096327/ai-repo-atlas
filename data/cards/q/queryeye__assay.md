# queryeye/assay

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/queryeye/assay) · [官网](https://queryeye.jp/en/assay.html) · 个人维护

**派生 LLM 权重的入货检查工具：不加载模型即可核对改动**

面向接收派生 LLM 权重（微调、abliteration 等编辑、量化）的用户，在不加载、不执行模型文件的前提下，将派生版与基座版对比：检查 tokenizer 差异、chat template 哈希、config 键级差异、捆绑的 Python/pickle（静态扫描 opcode，合并 picklescan 结果）、safetensors/GGUF 结构与元数据，并计算权重差分张量的奇异值谱等形状特征。各检查报告由 assay report 合并为决策记录（JSON/Markdown）。声明文件决定判定阈值，无声明则输出 not_judged；README 明确检查是必要条件而非充分条件，不覆盖运行时行为对比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 不加载不执行模型文件，静态检查捆绑代码与 pickle opcode
- 与基座对比权重差分的形状特征（sha256、奇异值谱、单方向移除拟合）
- 多份检查报告合并为决策记录，未运行的检查始终列出
- 声明文件驱动判定，无内置阈值

## 适用场景

- 接收第三方微调或量化模型前核验是否有未声明的改动
- 对已下载到本地的模型权重做供应链安全检查
- 为模型分发流程生成可存档的检查决策记录

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Assay is an inspection tool for accepting derived LLM weights (fine-tuned versions, and versions edited by abliterat
> L18: |`assay files BASE DERIV`|Ways to modify a model other than the weights: the tokenizer (counts and ID ranges of the
> L25: - **The checks are a necessary condition, not a sufficient one.** Passing them does not remove the need for isolati

## 星数曲线

```mermaid
xychart-beta
    title "queryeye/assay 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-26"]
    y-axis "stars" 5 --> 11
    line [6, 8, 9, 10, 10]
```

2026-12-12 6 → 2026-12-26 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `6adce87aedac` · [字段定义](../../DATASET.md)*
