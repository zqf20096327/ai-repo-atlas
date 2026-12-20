# findkori/medical-record-skill

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/findkori/medical-record-skill) · [官网](https://findkori.com) · 个人维护 · 中文 README

**把家庭医疗记录整理为可溯源报告的 agent 技能**

一个面向 Claude Code、Codex 等 AI 助手的技能包，把扫描件、照片、PDF 和医院导出资料按固定流程处理：转换为每人每次就诊一条记录并保留原始文件索引，分析生成家属通俗版与医生版两份报告，按需再以网页、PDF 等形式呈现。实验室数值按参考变化值判读趋势，差异与疑点进入 verify/ 待核清单。本地运行，数据不外传；声明输出仅为就诊参考材料，不构成诊断。需 Node.js 18+ 与 Python 3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三阶段工作流：Convert→Analyze→Present，每阶段只依赖上一阶段输出
- 每条记录标注来源文件与页码，报告语句可追溯到记录编号
- 数值趋势由脚本计算，同一输入结果一致；差异进 verify/ 待核清单
- 原文件重命名、只读并封存；分享前先征询用户

## 适用场景

- 整理家人多年的化验单、出院小结并生成通俗解读
- 就诊前生成给医生看的一页摘要或可打印网页
- 复查新报告后更新分析并追问针对性问题（如肾功能变化）

## 场景标签

`工作流自动化` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L11:  Agent skill for Claude Code
> L188: written in Chinese; the assistant replies in your language, and stage 1 records are in

## 星数曲线

```mermaid
xychart-beta
    title "findkori/medical-record-skill 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-17 3 → 2026-12-20 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e5fe902e02bd` · [字段定义](../../DATASET.md)*
