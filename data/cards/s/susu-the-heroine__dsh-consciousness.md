# susu-the-heroine/dsh-consciousness

⭐ 8 · JavaScript · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/susu-the-heroine/dsh-consciousness) · [官网](https://www.npmjs.com/package/shihai-mcp) · 个人维护 · 中文 README

**给 DSH 的本地离线长期记忆与语义检索插件**

面向 DeepSeek Harness（DSH）桌面端的记忆插件：记事实、情绪、原话，一条记忆一个神经元，写入原子化并自动备份。检索采用语义、字面、实体三路召回加句子级重排；向量模型为自研 102.2M 参数 int8 量化模型，随包分发，全程在 Node 进程内推理，不联网、不装 Python。提供星图、记忆库、归档等页面，支持按曲线衰减、四档生命周期、批注/怀疑/钉时间三种纠错方式，以及导出为 Markdown。仅保证中文，仅在 Windows 的 DSH 桌面 Web 端验证过；许可证为 PolyForm Noncommercial，仅限非商业使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三路召回加重排，T2Ranking 3371 条实测 top1 89.5%
- 自研量化向量模型随包分发，本机推理不联网
- 记忆衰减、生命周期分级与三种不改原文的纠错机制
- 提供 MCP 与 OpenAI 兼容接口

## 适用场景

- 让 DSH 聊天时自动带出长期记忆上下文
- 本地离线环境下存查个人对话记忆
- 导出记忆为纯文本文件做备份或迁移

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L7: 识海是给 DSH 用的长期记忆插件：记事实、记情绪、记原话，装完不联网也能查。
> L55: 自带自研向量模型（102.2M 参数、512 维，int8 98.9 MB），语义比对全在本机算，一个字都不出你这台电脑。
> L205: 二、只在 DeepSeek Harness 的桌面 Web 端验过，Windows 上。别的宿主、别的平台、别的版本，没验。

## 星数曲线

```mermaid
xychart-beta
    title "susu-the-heroine/dsh-consciousness 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-06", "2026-12-12", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 9
    line [5, 6, 7, 8, 8]
```

2026-11-30 5 → 2026-12-26 8（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `4034e9ad3967` · [字段定义](../../DATASET.md)*
