# mertkayacs/jevalt

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/mertkayacs/jevalt) · [官网](https://jevalt.mertkayacs.com) · 组织维护

**面向英/土/德三语的 4B 决策模型，为每个选项输出概率**

JevAlt 是三个开放权重 4B 决策模型（英语 Deem-4B、土耳其语 Karar-4B、德语 Wähler-4B）及配套 `jevalt` 服务器与命令行：输入情境与候选选项，返回每个选项的校准概率，支持 choice/score/noul 三类问题与 abstain、coverage、reasoning 等可选扩展。Q4_K_M GGUF 构建在 CPU 上约 3 GB 内存即可运行，也可用 `--backend hf` 加载完整权重；训练与导出代码、训练数据及每次记录的决策均公开在 Hugging Face。面向需要本地部署决策分类的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个选项输出概率，来自一次前向的 next-token logits
- choice（最多 62 选项）、score（2-10 级）、noul（是概率）三类问题一次请求可混用
- Q4_K_M GGUF 构建在 CPU 上峰值约 3 GB 内存，可选 abstain/coverage/reasoning 扩展
- 实现 `POST /v1/systemone`，兼容 Jev 客户端；训练数据与决策记录公开

## 适用场景

- 将工单路由到 billing/technical/sales 等团队并附带置信度
- 在本地 CPU 环境做政策检查或选项分类，不依赖外部 API
- 对英语、土耳其语、德语各自用对应语言模型处理决策任务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L33: JevAlt is a set of three open-weights 4B decision models: Deem-4B for English, Karar-4B for Turkish and Wähler-4B f
> L45: |**A probability for every option**|Each answer comes from one forward pass over the model's next-token logits, wit
> L94: - `jevalt serve` runs a GGUF build with llama.cpp or the full weights with Transformers (`--backend hf`), and `jeva

## 星数曲线

```mermaid
xychart-beta
    title "mertkayacs/jevalt 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-11-08", "2026-11-12", "2026-12-09", "2026-12-17", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 4 --> 44
    line [7, 8, 9, 10, 40, 41, 40, 40]
```

2026-10-27 7 → 2026-12-25 40（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `be18d6e8308b` · [字段定义](../../DATASET.md)*
