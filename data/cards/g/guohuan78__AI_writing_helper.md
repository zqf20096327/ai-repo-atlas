# guohuan78/AI_writing_helper

⭐ 32 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/guohuan78/AI_writing_helper) · 个人维护 · 中文 README

**面向公众号作者的推文创作流水线工具**

网页形态的公众号推文创作工具，将选题、标题、大纲、逐段流式成稿、润色、摘要、封面创意组织为 1-8 步流程，支持逐步交互与一键自动成稿两种模式。本地 SQLite 语料库存已发表文章与选题历史，成稿时按字符 bigram 相关度注入文风参考并避开已用角度。导出带 front matter 的 Markdown，可对接 wechat-publisher 完成排版预览、存草稿送审与发表状态回显。需 Python 3.10+ 与自备模型 API Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 交互/一键成稿双模式，覆盖选题到导出的完整流程
- 本地 SQLite 语料库按 bigram 相关度注入文风参考与选题避重
- 多供应商切换：统一 OpenAI 兼容协议，双协议自动切换
- 导出 Markdown 后串联 wechat-publisher 排版、送审、发表

## 适用场景

- 公众号作者从主题一键生成完整推文草稿
- 逐步挑选标题与大纲后逐段生成并润色成稿
- 让成稿文风贴近自己过往发表的文章
- 生成后直接存公众号草稿并走审批发表流程

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: 面向公众号作者的推文创作工具：从选题到成稿的一条生产线，在网页里完成选题、标题、大纲、逐段成稿和摘要，导出带 YAML front matter 的 Markdown，可直接交给 wechat-publisher 自动排版、存草稿、
> L33: 模型调用统一走 OpenAI 兼容协议（官方 OpenAI SDK），「设置」里切换供应商即可，每个供应商的 Key 独立保存（`config.json` 的 `api_keys`），切换时自动载入对应 Key、官方地址与默认模型
> L21: 4. **成稿**：按大纲逐段流式生成，边写边出字；语料库有存货时自动注入文风参考。

## 星数曲线

```mermaid
xychart-beta
    title "guohuan78/AI_writing_helper 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-27 32 → 2026-12-26 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f5f7150c46ff` · [字段定义](../../DATASET.md)*
