# soummarin/pocket-omr-backend

⭐ 4 · Python · 推送 2026-12-27 · [GitHub](https://github.com/soummarin/pocket-omr-backend) · 个人维护

**教师用手机照片批量判分选择题答题卡的后端 API**

Pocket OMR 的核心服务，提供 REST API：生成带二维码与对齐标记的可打印答题卡 PDF，接收手机拍摄或压缩包上传的答卷，经页面定位矫正、MobileNetV3 手写姓名识别、YOLOv8 气泡检测加 CNN 涂卡分类的流水线完成判分，并与花名册做加权 Levenshtein 匹配。低置信度与双涂题目标记待教师复核，失败卷保持 pending 可重判。基于全异步 FastAPI + PostgreSQL + MinIO，Docker Compose 启动。限制：仅支持自家的答题卡版式，无公开的端到端准确率数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手写姓名识别（MobileNetV3）加模糊匹配自动关联学生
- YOLOv8 气泡检测 + CNN 涂卡分类 + 墨迹安全网兜底
- 低置信度/双涂标记人工复核，失败卷可重新判分
- 生成带二维码与对齐标记的 PDF 答题卡

## 适用场景

- 教师用手机拍整班答题卡自动出成绩
- 从 Excel/CSV 花名册导入学生并自动匹配手写姓名
- 导出每场考试的逐人成绩与均分到 Excel

## 场景标签

`目标检测` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Grade multiple-choice exams from smartphone photos. A teacher photographs the filled answer sheets, and the system
> L17: - **Computer vision pipeline:** page detection and perspective correction, a YOLOv8 bubble detector, a CNN bubble c

## 星数曲线

```mermaid
xychart-beta
    title "soummarin/pocket-omr-backend 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0b9a63eace35` · [字段定义](../../DATASET.md)*
