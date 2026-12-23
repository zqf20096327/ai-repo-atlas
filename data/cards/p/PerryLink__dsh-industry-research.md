# PerryLink/dsh-industry-research

⭐ 231 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-industry-research) · [官网](https://www.npmjs.com/package/dsh-industry-research) · 个人维护 · 中文 README

**给 DeepSeek Harness 加行业研究工作流的研究支持插件**

DeepSeek Harness 的社区插件（与官方无关），把行业研究拆成可回放流水线：登记来源（SHA-256 哈希）、构建产业链图、按主题/RSS 跟踪政策要闻、扫描公司生成速览卡，最后经契约闸门组装带来源引用的可核查报告。核心计算为本地确定性读写，不额外调用模型；每个带值指标必须绑定 sourceRef，缺口显式标注，缺失可选能力时响亮失败或如实降级。仅读公开来源，声明不构成投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个工作区工具：来源登记、产业链建图、政策/要闻跟踪、公司扫描、报告组装
- 每个带值指标必须绑定 SHA-256 溯源的 sourceRef，缺口显式保留为槽位
- versions.jsonl 追加式账本校验每次落盘哈希，支持中英双语方法论技能
- 离线模式与白/黑名单可控联网，零遥测

## 适用场景

- 构建某行业的上中下游产业链图并标注数据缺口
- 持续跟踪特定行业的公开政策与要闻
- 批量扫描多家公司资料生成研究速览卡
- 生成每个数字带来源与日期的可核查研究报告

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的行业与公司研究领域包：提供 5 个工作区工具、2 套中英双语方法论技能与追加式版本账本 `versions.jsonl`。任何带值的指标都必须绑定已登记的 `sourceRef`，无值槽位
> L31: `dsh-industry-research` 把行业研究拆成一条可回放的流水线：先登记来源并构建产业链结构图，再跟踪公开源政策与要闻，然后扫描公司生成速览卡，最后组装成可核查报告。每个带值的指标必须带 `sourceRef`，每
> L74: |声明权限|`fs:workspace-write`、`network:ctx-web-only`、`session:read`、`native-code:none`；仅读写工作区内研究目录，零原生二进制|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-industry-research 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-23"]
    y-axis "stars" 225 --> 232
    line [226, 227, 228, 229, 230, 231, 231]
```

2026-11-24 226 → 2026-12-23 231（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `17c07f88078d` · [字段定义](../../DATASET.md)*
