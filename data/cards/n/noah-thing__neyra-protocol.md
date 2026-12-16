# noah-thing/neyra-protocol

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/noah-thing/neyra-protocol) · [官网](https://neyra.run) · 个人维护

**面向本地语言模型的调优、编辑与验证命令行工具**

Neyra 是一个终端工具，用于修改本地语言模型并度量修改效果。功能包括：训练前检查数据集（tune lint）、在 Apple Silicon 上训练 LoRA 并保存为可逐位还原的补丁（tune train）、将调优结果与基座模型、few-shot 提示和量化文件在同一测试集上对比打分（tune verdict）；还支持直接向 safetensors 权重写入事实或移除推理循环（edit/fix），以 MEMIT 方法跨 MLP 层求解。补丁绑定基座模型摘要，可验证、可签名，提供 MCP server 与 GitHub Action。edit 目前仅支持改写事实与移除循环，测试主要在小模型上进行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- tune verdict 将基座、few-shot 提示、调优模型与量化文件在同一测试集上对比，带置信区间
- 模型编辑以补丁形式保存，绑定基座摘要，可逐位还原
- 支持 OpenSSF 模型签名与 CycloneDX 的签署与验证命令
- 提供 MCP server、GitHub Action 与 hf-neyra 子命令

## 适用场景

- 训练 LoRA 前检查训练数据的格式问题
- 判断调优收益是否在量化后的 GGUF 文件中保留
- 向模型权重直接写入事实并生成可撤销补丁
- 在 CI 中校验合并模型与适配器一致

## 场景标签

`微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L20: Neyra is a terminal tool for changing local language models and measuring what the change did.
> L84: `tune train` lints the data, runs a LoRA through mlx-lm and saves the change as a patch beside the adapter. Your ba
> L181: |`neyra mcp`|MCP server for agents, with a fixed budget, a sealed holdout and a hash chained ledger|

## 星数曲线

```mermaid
xychart-beta
    title "noah-thing/neyra-protocol 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-16"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-16 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `0f2c23888f65` · [字段定义](../../DATASET.md)*
