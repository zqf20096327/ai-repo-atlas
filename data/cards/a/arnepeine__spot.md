# arnepeine/spot

⭐ 8 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/arnepeine/spot) · 个人维护

**为开发/行业团队提供从自由文本生成有效结构化数据的微型语言模型**

SPOT 提出一类单一用途、输出带类型的微型语言模型（135M 参数）：架构分两层，行业预训练的多语言领域基座之上，按输出类型微调小专家。模型只填充少量紧凑字段，由确定性 builder 生成完整目标格式（JSON Schema、XML、EDI、HL7 FHIR、UBL），validator 校验，输出默认有效、无需重试或受限解码。仓库含训练、评估与运行时的首个实现及发票行示例；专家可在笔记本 GPU 上约十分钟完成训练，本地 CPU 推理，数据不出本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 135M 参数专家，10 分钟微调、CPU 上约 100ms 推理
- 模型+builder+validator 三段式保证 100% 有效输出
- 多语言：药物案例覆盖 21 种欧盟语言、10,000 个品牌名
- 每个 SPOT 一个文件夹（manifest/builder/generate），可按 schema 自建

## 适用场景

- 把 ICU 自由文本用药医嘱转成有效 HL7 FHIR MedicationRequest
- 把发票行文本抽取为 EN 16931/UBL 合规数据
- 在无 GPU、数据不能上云的医院或公共机构本地运行文本抽取
- 为自己的 JSON Schema 训练专用抽取专家

## 场景标签

`微调` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L17:  One tiny language model per output type. Free text in, valid typed data out, on any CPU.
> L28: > **We propose a new class of language models: SPOTs, tiny micro experts that each do exactly one job.**
> L61: |🧠|**Model** (learned)|A 135M expert, fine-tuned on the domain base, reads the text in any language and fills a few

## 星数曲线

```mermaid
xychart-beta
    title "arnepeine/spot 星数(近 6 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-18"]
    y-axis "stars" 5 --> 41
    line [33, 35, 36, 38, 8, 8]
```

2026-12-06 33 → 2026-12-18 8（-25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b7661c1012c3` · [字段定义](../../DATASET.md)*
