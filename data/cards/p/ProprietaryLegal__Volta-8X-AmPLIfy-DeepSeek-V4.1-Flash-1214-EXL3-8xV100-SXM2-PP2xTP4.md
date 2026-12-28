# ProprietaryLegal/Volta-8X-AmPLIfy-DeepSeek-V4.1-Flash-1214-EXL3-8xV100-SXM2-PP2xTP4

⭐ 46 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/ProprietaryLegal/Volta-8X-AmPLIfy-DeepSeek-V4.1-Flash-1214-EXL3-8xV100-SXM2-PP2xTP4) · [官网](https://huggingface.co/ProprietaryLegal/Volta-8X-AmPLIfy-DeepSeek-V4.1-Flash-1214-EXL3-8xV100-SXM2-PP2xTP4) · 个人维护

**在 8 张 V100 上运行 DeepSeek-V4.1-Flash 的量化推理部署方案**

将 DeepSeek-V4.1-Flash-1214 部署在八张 Tesla V100-SXM2 32GB 卡上的完整构建：混合 4-bit 原版与 EXL3（平均 2.4bpw）的 15,360 个路由专家全部放入显存，采用 PP2xTP4 流水线布局、DSpark 投机解码、4×524K 上下文槽，通过 vLLM 的 SM70 分支（1Cat-vLLM）提供 OpenAI 兼容 API。脚本从 Ubuntu 24.04 起自动安装编译器、Python 包、模型文件并运行冒烟测试；README 附速度表、显存占用与与全精度模型的逐位置 token 一致性对比数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 7,449 个专家保留原版 4-bit、7,911 个重编码为 EXL3，按使用频率与误差分配形式
- 支持 524,288 token 上下文的 4 个并发槽位与显存借用机制
- vLLM 的 SM70 分支与 79 个自建内核随仓库附带完整源码
- 提供与全专家原格式模型的 KL 散度与首选 token 一致性量化对比

## 适用场景

- 在旧款 V100 服务器上本地运行长上下文大模型
- 通过 OpenAI 兼容 API 在局域网内提供多路并发对话服务
- 法律文本场景下的本地化长文档处理（评测含法条与法律问答）

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: # Volta 8X AmPLIfy: DeepSeek-V4.1-Flash-1214 on eight V100-SXM2 32 GB cards, every routed expert on the cards (PP2 x
> L6: experts in card memory (7,449 in the model's own 4-bit format, 7,911 in EXL3 at 2.4 bits a weight on average), four 
> L127: - Eight V100-SXM2 32 GB cards as two NVLink boards of four. Tensor parallelism stays inside a board; the one pipel

## 星数曲线

```mermaid
xychart-beta
    title "ProprietaryLegal/Volta-8X-AmPLIfy-DeepSeek-V4.1-Flash-1214-EXL3-8xV100-SXM2-PP2xTP4 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-28"]
    y-axis "stars" 42 --> 47
    line [43, 46]
```

2026-12-27 43 → 2026-12-28 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `074aa6fbbf25` · [字段定义](../../DATASET.md)*
