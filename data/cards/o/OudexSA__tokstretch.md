# OudexSA/tokstretch

⭐ 8 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/OudexSA/tokstretch) · 个人维护

**粘贴一次的提示词指令，减少 AI 回答冗余、节省用量额度**

Tokstretch 是一段可粘贴到 AI 助手自定义指令设置中的短文本（Lite 约 55 词 / Full 约 150 词），要求模型直接回答、按问题长度匹配回答规模、编辑请求只返回改动部分、不丢事实与安全警告。提供英文/阿拉伯文/法文版本，附 open benchmark 脚本（仅用 Python 标准库）测量回答长度、指令自身成本、事实保留率。README 明确说明适用条件：按 token/compute 计费的套餐、长对话、编辑类请求时才有节省；按消息数计费或问题很短时可能不划算。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Lite（约55词）与 Full（约150词）两档自定义指令文本
- 附开源基准脚本，测量回答长度、指令自身成本与事实保留
- 支持无 API key 的手动模式，可从日常使用的 App 收集答案跑基准
- 英文/阿拉伯语/法语三语指令与基准场景

## 适用场景

- 长对话中反复被冗余回答消耗 token 额度时粘贴精简指令
- 让模型在编辑请求时只返回改动部分而非重发全文
- 用自己的模型跑基准并贡献结果到 results/

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L8: Everyone who uses AI models knows this message. Part of the reason for it is that answers carry a lot of filler: the
> L41: Answer directly: no greeting, flattery, restating my question or closing summary. Match length to the question: 1-3
> L121: With an API key (only the Python standard library is needed):

## 星数曲线

```mermaid
xychart-beta
    title "OudexSA/tokstretch 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-21 8 → 2026-12-22 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `92b052f26ce6` · [字段定义](../../DATASET.md)*
