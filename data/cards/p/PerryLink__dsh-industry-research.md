# PerryLink/dsh-industry-research

⭐ 233 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-industry-research) · [官网](https://www.npmjs.com/package/dsh-industry-research) · 组织维护 · 中文 README

**DeepSeek Harness 的行业研究插件：可核查证据链式报告**

面向 DeepSeek Harness 的社区插件（与官方无关），把行业与公司研究拆成流水线：登记来源（SHA-256 快照）、构建产业链图、跟踪公开政策与要闻、扫描公司生成速览卡，最后经契约闸门组装可核查报告。每个带值指标必须绑定 sourceRef，无值槽位显式留缺口；提供 5 个工具与 2 套中英双语方法论技能，核心计算为本地确定性读写，不额外调用模型；仅研究用途，不解析 PDF。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个工作区工具 + 2 套中英双语方法论技能
- 带值指标强制绑定 sourceRef，缺口显式声明，无来源数值响亮报错
- versions.jsonl 追加式账本对每次落盘做 SHA-256 校验
- 声明零遥测、offline 模式可完全离线运行

## 适用场景

- 构建并维护某行业的上中下游产业链图并标注数据缺口
- 跟踪公开政策与行业要闻形成版本化时间线
- 批量扫描公司资料生成研究速览卡
- 生成每个数字带来源与日期的可核查行业报告

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的行业与公司研究领域包：提供 5 个工作区工具、2 套中英双语方法论技能与追加式版本账本 `versions.jsonl`。任何带值的指标都必须绑定已登记的 `sourceRef`，无值槽位
> L35: `dsh-industry-research` 把行业研究拆成一条可回放的流水线：先登记来源并构建产业链结构图，再跟踪公开源政策与要闻，然后扫描公司生成速览卡，最后组装成可核查报告。每个带值的指标必须带 `sourceRef`，每

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-industry-research 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-24", "2026-12-28", "2027-01-01"]
    y-axis "stars" 226 --> 234
    line [227, 228, 229, 230, 231, 232, 233, 233]
```

2026-12-02 227 → 2027-01-01 233（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5d9a47caf053` · [字段定义](../../DATASET.md)*
