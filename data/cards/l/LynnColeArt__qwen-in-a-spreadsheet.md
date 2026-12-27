# LynnColeArt/qwen-in-a-spreadsheet

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/LynnColeArt/qwen-in-a-spreadsheet) · 个人维护

**把 Qwen 3.5 权重存进表格文件并用 llama.cpp 推理的演示项目**

一个 541 MiB 的 LibreOffice Calc 工作簿，将 Qwen 3.5 0.8B Q4_0 检查点的全部权重与分词器以 Base64 块存入 31,280 个单元格，Tensor Index 记录 320 个张量的偏移映射。启动脚本从单元格解码出临时 GGUF 文件并校验 SHA-256，随后由 llama.cpp 的 llama-server 在 CPU 上运行推理，聊天消息在表格单元格中输入与输出；工作簿内的 RMSNorm 公式可用检查点增益实际重算归一化。支持从固定的 GGUF 重新打包生成工作簿。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Qwen 3.5 0.8B Q4_0 检查点完整存入 31,280 个表格单元格
- 解码后 SHA-256 与发布检查点比对校验
- 表格内输入消息、输出回复，支持 /new 开新上下文保留历史
- RMSNorm 工作表公式可用真实检查点增益重算归一化

## 适用场景

- 以表格文件形式分发与运行一个本地量化 LLM
- 在电子表格中演示查看模型归一化的计算过程
- 从 GGUF 检查点重新打包生成权重工作簿

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A 541 MiB LibreOffice Calc workbook that stores the complete Qwen 3.5 0.8B Q4_0 checkpoint in 31,280 cells. The mode
> L12: The launcher creates `Weights Chat.ods` and saves the transcript after each reply. At startup it decodes the cells 

## 星数曲线

```mermaid
xychart-beta
    title "LynnColeArt/qwen-in-a-spreadsheet 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-27 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8d90a910ad5b` · [字段定义](../../DATASET.md)*
