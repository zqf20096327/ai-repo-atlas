# segfltt/qwen3-russian-nli-critic

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/segfltt/qwen3-russian-nli-critic) · [官网](https://segfltt.github.io/qwen3-russian-nli-critic/) · 个人维护

**俄语 NLI 断言核验工具：判断句子是否被文本支持**

本地运行的俄语断言核验器：给定一段文本和最多八条断言，输出支持/矛盾/证据不足三类评分。V4 版本将 Qwen3-1.7B Q8_0 GGUF 与 RuBERT-tiny2 ONNX 的分数以 0.65/0.35 权重在 log 空间合并，阈值化后给出 recheck/evidence/verify/abstain/pass 动作。提供 Open WebUI action、独立浏览器 UI、CLI 与 loopback HTTP API 四种使用方式；模型下载固定 revision 并校验 SHA-256。README 明确标注为实验性，在陌生任务类型上 800 条不支持的断言中 90 条被显式放行，建议结果仅用于引导人工复核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Qwen3-1.7B GGUF + RuBERT ONNX 双模型分数合并的本地推理
- 四种使用入口：Open WebUI action、浏览器 UI、CLI、HTTP API /check
- 下载器固定模型 revision 并对三个文件校验 SHA-256
- 附带 V4 基准数据：标签准确率、告警召回与误报计数

## 适用场景

- 在 Open WebUI 中对模型回答做俄语事实一致性检查
- 本地离线核验文档与多条断言之间的支持/矛盾关系
- 复现或交互式浏览 V4 基准评测结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: **Does a Russian claim follow from the text?** Give this local verifier a passage and up to eight claims. It scores 
> L65: V4 pools Qwen3-1.7B Q8_0 and RuBERT-tiny2 ONNX scores with weights 0.65 and 0.35 in log space. Temperature is 1.25.

## 星数曲线

```mermaid
xychart-beta
    title "segfltt/qwen3-russian-nli-critic 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `46ebc4e76be1` · [字段定义](../../DATASET.md)*
