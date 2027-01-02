# TheVicky1/Safai_OS

⭐ 25 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/TheVicky1/Safai_OS) · 个人维护

**面向市政与市民的垃圾检测与清运核验平台**

开源的市政垃圾治理操作系统：以 YOLO11s 模型在 768px 分辨率下检测 5 类垃圾材料， citizen 上报后由系统派单给清运司机，需前后对比照片并经报告者或市政管理员双 actor 核验后发放 Safai Coins 奖励。后端为 FastAPI，数据层为 Supabase 上的 PostgreSQL 17，全部 16 张表启用 Row-Level Security，并提供追加式审计日志、防自我核验的反欺诈规则。需 Python 3.11、Docker 与 Supabase CLI 本地部署。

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

- YOLO11s 检测引擎：5 类材料分类，含 CoarseDropout 遮挡不变性训练实验
- 自建 10,000+ 张标注图像数据集，划分间零泄漏，附印度街景独立基准集
- 双 actor 清理核验与 7 天未响应自动升级市政审查机制
- 100% 表覆盖的 RLS 策略与追加式防篡改审计日志

## 适用场景

- 市民拍照上报露天垃圾堆并追踪处理进度
- 市政部门向清运司机派发可核验的清运任务
- 通过奖励账本激励经核验的垃圾清理行为

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L30: SafaiOS is an open-source, server-authoritative **Civic Waste Intelligence & Municipal Operating System**. Built on
> L61: |**YOLO11s Detection Engine**|Real-time object detection at 768px (`E002` baseline & `E004` CoarseDropout) classify
> L32: 1. **Instant AI Detection**: High-resolution waste localization and classification across five material categories.

## 星数曲线

```mermaid
xychart-beta
    title "TheVicky1/Safai_OS 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-31", "2027-01-02"]
    y-axis "stars" 17 --> 26
    line [18, 20, 22, 23, 24, 25, 25]
```

2026-12-03 18 → 2027-01-02 25（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `32bb15f30f64` · [字段定义](../../DATASET.md)*
