# JoeG592/pad-robin-action-kb

⭐ 17 · JavaScript · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/JoeG592/pad-robin-action-kb) · 个人维护

**供 AI 助手使用的 PAD Robin 动作知识库：1,135 条可粘贴校验的动作参考**

Power Automate Desktop 的 Robin 脚本语言参考知识库。因官方 Robin 文档已于 2021 年下线，该仓库提供 1,135 条动作（46 个模块）、44 种参数类型参考、经典版与 Power Fx 版两套数据，以及 456 条探针粘贴记录。使用方式为让模型做查表与填值而非生成代码：从 KB 选动作、复制 golden example、按 Type Reference 格式化参数。全部示例在 PAD 2.74 两个 build 上重新粘贴验证，零错误。附部署 KB 与 Solutions KB 两个流程运维指南，CC BY 4.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,135 条 Robin 动作记录，含模板、golden example、类型化参数与同动作的其他 selector 形式
- 经典版与 Power Fx 版两套 KB 数据（各 1,135 条）
- 456 条探针粘贴语料，全部在 PAD 2.74 上重新验证
- 提供 PROMPT.md 系统提示词与部署/Solutions 两个补充知识库

## 适用场景

- 让 AI 助手生成能直接粘贴进 PAD Designer 的桌面流程脚本
- 查询某动作的参数类型、枚举合法值与 ON ERROR 处理支持
- 了解 Robin 语法规则（转义、变量引用、UNC 路径等）
- 通过代码方式部署流程或在租户间迁移 Power Platform 解决方案

## 场景标签

 · 领域:RPA/开发者知识库

## 证据(README 行号)

> L1: # PAD Robin Action Knowledge Base
> L3: A paste-validated reference for the Robin scripting language behind Power Automate Desktop (PAD), built so AI assist
> L21: |`PROMPT.md`|A system prompt that turns a model into a template filler over these two files. This is how the data i

## 星数曲线

```mermaid
xychart-beta
    title "JoeG592/pad-robin-action-kb 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 11 --> 18
    line [12, 14, 15, 16, 17, 17]
```

2026-12-02 12 → 2026-12-31 17（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `98cd1a798844` · [字段定义](../../DATASET.md)*
