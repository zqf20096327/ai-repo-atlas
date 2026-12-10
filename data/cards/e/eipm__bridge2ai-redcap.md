# eipm/bridge2ai-redcap

⭐ 19 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/eipm/bridge2ai-redcap) · [官网](https://protocols.b2ai-voice.org/) · 组织维护

**Bridge2AI-Voice 语音健康研究协议与 REDCap 数据采集资源库**

面向语音作为健康生物标志物研究的数据采集资源库：收录 Bridge2AI-Voice 项目的成人（通用对照、嗓音障碍、情绪精神、呼吸、神经退行性 5 类）与儿童（2-4/4-6/6-10/10+ 四个年龄段）协议，配套问卷、声学任务、录音条目、电子知情同意与多语言 PDF 清单。REDCap 部分以可导入工件形式发布：Project XML 一步导入、Data Dictionary CSV、Code Book、66 个按表单的 ZIP 及西班牙语 MLM 翻译包。研究由 Weill Cornell Medicine CTSC 支持，附 Zenodo 数据集与多篇论文引用条目。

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

- 成人 5 类与儿童 4 个年龄段的语音采集协议（问卷/声学任务/录音条目结构化）
- REDCap 工件含 Project XML、Data Dictionary CSV、Code Book 与 66 个按表单 ZIP
- 内嵌英语+西班牙语（es-419）多语言管理（MLM）翻译覆盖
- 提供新建项目、并入现有项目、按表单选配三种 REDCap 导入路径

## 适用场景

- 在 REDCap 中搭建语音健康研究的标准化数据采集项目
- 按需选用个别问卷或声学任务表单并入自有研究项目
- 引用或复用 Bridge2AI-Voice 成人/儿童协议开展语音生物标志物研究

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: Bridge2AI-Voice Protocols and REDCap resources for the Bridge2AI-Voice project.
> L163: The Bridge2AI-Voice REDCap project ships as a set of importable artifacts — a full Project XML for one-step import

## 星数曲线

```mermaid
xychart-beta
    title "eipm/bridge2ai-redcap 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-19", "2026-12-10"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-11 18 → 2026-12-10 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-29 · 置信度 high · 依据 README sha `6e6c4b75f9c2` · [字段定义](../../DATASET.md)*
