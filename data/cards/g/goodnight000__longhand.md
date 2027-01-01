# goodnight000/longhand

⭐ 3 · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/goodnight000/longhand) · 组织维护

**训练写出人类语感而非套路化 AI 文风的写作 LLM**

一个开源社区项目，目标是训练专注写作技艺的 LLM：将研究/综合与声音/技艺分离，上游研究员从资料生成可claim定位的 Research Dossier，Longhand 模型负责叙述顺序、读者状态、比例取舍与语气，覆盖 script/essay/report/fiction 四种模式。采用三层方法：人类写作的 LoRA SFT、基于 ModernBERT 小评委的测试时段落重排、FTPO 口头禅清除。全程开源技术栈，监督数据仅用人类书写 token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层训练方法：LoRA SFT + ModernBERT 段落重排评委 + FTPO catchphrase 清除
- 监督后训练数据 100% 人类书写，禁用合成 LLM 文本
- 四种显式写作模式（script/essay/report/fiction）与读者结果导向的评分标准
- 100% 开源训练/推理栈，含来源清单与洁室数据规则

## 适用场景

- 为需要人类语感的长文/脚本写作训练专用模型
- 从结构化研究资料生成署名式叙述文本
- 参与后训练数据洁室与忠实性审计

## 场景标签

`微调` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **An open-source collective training a craft-focused LLM that turns structured, claim-addressable Research Dossiers 
> L9: 2. **Longhand (Craft Writer)** handles **order of revelation, reader-state setup, selection/proportion, attribution,

## 星数曲线

```mermaid
xychart-beta
    title "goodnight000/longhand 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `89675d9e4bbd` · [字段定义](../../DATASET.md)*
