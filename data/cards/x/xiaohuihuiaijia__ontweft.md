# xiaohuihuiaijia/ontweft

⭐ 3 · Python · Apache-2.0 · 推送 2026-11-13 · [GitHub](https://github.com/xiaohuihuiaijia/ontweft) · [官网](https://github.com/xiaohuihuiaijia/ontweft#readme) · 组织维护 · 中文 README

**自部署知识图谱平台：把产品资料变成可追溯本体**

自部署的本体建模与知识管理系统，核心功能是把 CSV/XLSX 业务表、PostgreSQL 数据和 PDF/Office 文档连接为带证据引用的知识图谱，每个对象与关系可回查原文依据，支持字段权限、修订历史与版本化审计。AI 用于文档理解和本体起草建议，产出进入可编辑候选，需人工确认后发布；手工建模与确定性导入无需模型 Key。架构为 PostgreSQL + FastAPI 单体服务，无需图数据库或向量服务。当前为 Enterprise Beta，界面以中文为主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 证据回链：图谱中的结论可跳回原文核对依据
- CSV/XLSX/PostgreSQL 确定性导入，无需 AI Key
- AI 辅助本体起草，提案与手工变更共用差异说明，需人工审批
- 无需图数据库、向量服务、OCR、GPU 或本地常驻模型

## 适用场景

- 把产品规格表、库存表和手册整合为可查询的业务图谱
- 筛选产品型号并核对适用条件的原文依据
- 团队协作维护带权限、版本与审计的知识模型
- 用文档理解提取 PDF/Office 中的类型、属性与关系候选

## 场景标签

`知识图谱` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L4:  自部署 · AI 辅助本体建模 · Apache-2.0 简体中文 · English
> L60: 只有 **数据、本体、对象、图谱、设置** 五个主入口。核心是一套 PostgreSQL、一个 API 服务和现有 worker。无需额外图数据库或向量服务；手工建模和确定性采集无需 AI Key。非核心连接器、知识与自动化按需启
> L105: 页面进度与证据版本可追溯；修改业务要求可复用基础识别。模型产出进入可编辑候选，不能执行任意 SQL、直接发布模型或绕过实例导入确认。**无需独立 OCR、GPU 或常驻本地模型服务；配置外部模型后，调用按供应商计费。**

## 星数曲线

```mermaid
xychart-beta
    title "xiaohuihuiaijia/ontweft 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `77e899ae47db` · [字段定义](../../DATASET.md)*
