# eipm/bridge2ai-redcap

⭐ 19 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/eipm/bridge2ai-redcap) · [官网](https://protocols.b2ai-voice.org/) · 组织维护

**Bridge2AI-Voice 项目的 REDCap 协议与数据字典资源库**

为 Bridge2AI-Voice（声音作为健康生物标志物）研究项目提供 REDCap 资源：成人（通用对照、嗓音障碍、情绪精神、呼吸、神经退行性疾病）与儿科（2-4/4-6/6-10/10+ 岁分段）采集协议，含声学任务、问卷、诊断、电子知情同意与录音清单。REDCap 工件以 Project XML（内置英/西双语 MLM 覆盖层）、Data Dictionary CSV、Code Book、逐量表 ZIP 等形式提供，并给出三种导入路径与 Zenodo 引用。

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

- 成人 5 类与儿科 4 个年龄段的完整采集协议文档
- REDCap 一键导入的 Project XML，内嵌英+西（es-419）多语言覆盖层
- 变量重命名 crosswalk 与字段历史支持跨版本数据对齐
- 66 个逐量表 ZIP 支持选择性导入

## 适用场景

- 在 REDCap 中一键建立 Bridge2AI-Voice 采集项目
- 只挑选部分量表 ZIP 导入到已有研究项目
- 跨版本比对导出数据时用变量 crosswalk 对齐字段

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: Bridge2AI-Voice Protocols and REDCap resources for the Bridge2AI-Voice project.
> L163: The Bridge2AI-Voice REDCap project ships as a set of importable artifacts — a full Project XML for one-step import
> L143: > Sigaras, A., Zisimopoulos, P., Tang, J., Salvi Cruz, S., Ramos, J. M., Rameau, A., Ghosh, S. S., Elemento, O., B

## 星数曲线

```mermaid
xychart-beta
    title "eipm/bridge2ai-redcap 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-27 19 → 2026-12-26 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6432716cce33` · [字段定义](../../DATASET.md)*
