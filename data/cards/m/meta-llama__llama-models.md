# meta-llama/llama-models

⭐ 7,753 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/meta-llama/llama-models) · 组织维护

**Meta Llama 模型官方仓库：下载 CLI 与推理工具**

meta-llama 官方仓库，提供 llama-models CLI 用于列出、描述和下载 Llama 系列模型权重与 tokenizer（需在 Meta 网站接受许可后经签名 URL 下载），并附 llama3/llama4 示例推理脚本，支持 FP8/Int4 量化降低显存占用。权重经许可审批后可获取，链接 24 小时过期；也提供 Hugging Face 下载渠道。面向需要直接运行 Llama 模型的开发者与研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama-model CLI 管理 Llama 2 至 Llama 4 全系列权重的下载
- 官方推理脚本与 torchrun 示例，含 Instruct/Base 模型用法
- 支持 FP8 与 Int4 混合精度量化推理
- 同时提供 Hugging Face transformers 与原生格式权重

## 适用场景

- 下载 Llama 模型权重用于本地推理实验
- 用官方脚本在多 GPU 上运行 Llama4 推理
- 以量化模式在更少 GPU 上运行大尺寸模型

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Llama is an accessible, open large language model (LLM) designed for developers, researchers, and businesses to buil
> L34: 4. Install the Llama Models CLI: `pip install llama-models`. (**<-- Start Here if you have received an email alread
> L65: Example scripts are available in `models/{ llama3, llama4 }/scripts/` sub-directory. Note that the Llama4 series of

## 星数曲线

```mermaid
xychart-beta
    title "meta-llama/llama-models 星数(近 20 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7729 --> 7755
    line [7731, 7733, 7732, 7734, 7735, 7736, 7738, 7739, 7738, 7739, 7740, 7742, 7743, 7744, 7745, 7747, 7748, 7749, 7752, 7753]
```

2026-12-02 7,731 → 2027-01-01 7,753（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d30f59a34889` · [字段定义](../../DATASET.md)*
