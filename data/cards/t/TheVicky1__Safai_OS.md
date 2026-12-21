# TheVicky1/Safai_OS

⭐ 24 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/TheVicky1/Safai_OS) · 个人维护

**面向市政与市民的垃圾事件检测-派单-闭环核验系统**

SafaiOS 是一个开源的市政垃圾治理操作系统，围绕城市垃圾事件的完整处置流程组织：YOLO11s 视觉模型对市民上报照片做五类材质检测与预分析，系统将核实事件派单给清运司机，通过前后对比照片与市民/管理员双角色核验防止"幽灵清理"，验证通过后以幂等账本发放 Safai Coins 奖励，并记录只追加审计日志。数据层为 Supabase 托管的 PostgreSQL 17，16 张表全部启用 RLS，客户端仅作展示层，状态变更均由服务端校验。快速启动依赖 Python 3.11、Docker Desktop 与 Supabase CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YOLO11s 检测引擎在 768px 分辨率下分类 5 类垃圾材质，配自建 10,000+ 图像数据集
- 双角色清理核验与自我核验禁止机制，7 天无响应自动升级市政审查
- 16 张表 100% RLS 覆盖、幂等奖励账本与只追加审计日志
- Citizen/Driver/Admin 三端展示层加服务端权威工作流治理

## 适用场景

- 市民上报街头垃圾并追踪清理闭环
- 市政部门派单清运车队并留存可核查证据
- 用垃圾检测数据集与模型实验记录做环境视觉研究

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L30: SafaiOS is an open-source, server-authoritative **Civic Waste Intelligence & Municipal Operating System**. Built on
> L32: 1. **Instant AI Detection**: High-resolution waste localization and classification across five material categories.
> L61: |**YOLO11s Detection Engine**|Real-time object detection at 768px (`E002` baseline & `E004` CoarseDropout) classify

## 星数曲线

```mermaid
xychart-beta
    title "TheVicky1/Safai_OS 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-21"]
    y-axis "stars" 15 --> 25
    line [16, 17, 18, 20, 22, 23, 24, 24]
```

2026-11-22 16 → 2026-12-21 24（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `88d786f2abb7` · [字段定义](../../DATASET.md)*
