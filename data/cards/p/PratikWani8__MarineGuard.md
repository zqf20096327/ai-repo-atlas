# PratikWani8/MarineGuard

⭐ 16 · JavaScript · 推送 2026-11-09 · [GitHub](https://github.com/PratikWani8/MarineGuard) · 个人维护

**面向海洋勘测清理团队的声呐图像水下垃圾与异常检测平台**

基于侧扫声呐（SSS）图像的水下垃圾与异常检测平台：用户上传声呐图像后由 AI 服务处理，检测幽灵渔网、沉船、管线等类别并生成边界框与检测元数据；结合置信度、危险评分等信号输出四级风险评估，在地图上按坐标可视化检测点，并提供分析仪表盘、清理任务组织与报告功能。技术栈为 React/Vite 前端、Node.js/Express/MongoDB 后端、Python/FastAPI + PyTorch + Ultralytics YOLO 的 AI 服务，Socket.IO 支持实时事件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SSS 声呐图像的目标检测，生成边界框与元数据（YOLO）
- 置信度+危险评分组合的四级风险评估
- 按地理坐标可视化检测点的海洋地图
- 分析仪表盘与 Socket.IO 实时更新

## 适用场景

- 海洋垃圾调查与幽灵渔网检测
- 沉船与海底管线/结构物筛查
- 清理任务的优先级规划
- 声呐数据的时空分析

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: > AI-powered underwater marine debris and anomaly detection platform using Side-Scan Sonar (SSS) imagery.
> L100: - Ultralytics YOLO
> L221: MarineGuard is designed as a decision-support platform for underwater survey and marine cleanup workflows.

## 星数曲线

```mermaid
xychart-beta
    title "PratikWani8/MarineGuard 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 15 --> 19
    line [18, 17, 16, 16]
```

2026-12-24 18 → 2027-01-01 16（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0982687724b5` · [字段定义](../../DATASET.md)*
