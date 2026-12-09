# Alqudimi/IdentiFaceCore

⭐ 18 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Alqudimi/IdentiFaceCore) · 组织维护

**人脸识别系统：可动态切换 AI 库并提供识别 API**

面向高性能人脸识别应用的核心系统：封装 InsightFace 与 DeepFace 两个后端库，支持不重启切换，检测层可选 MTCNN/RetinaFace，特征提取用 ArcFace/FaceNet，并通过 Milvus 向量数据库存储与检索向量，提供余弦相似度/欧氏距离与 ROC/DET 阈值调优工具。对外暴露 RESTful API（注册/识别/删除/统计），推荐以 Docker 与 docker-compose 部署。README 给出最低与推荐硬件配置，MIT 许可，由 Alqudimi Technology 维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- InsightFace 与 DeepFace 后端可在不重启的情况下切换
- MTCNN/RetinaFace 检测与 ArcFace/FaceNet 特征提取
- Milvus 向量数据库集成，支持 top-k 识别检索
- 提供 RESTful API 与 Docker/docker-compose 部署

## 适用场景

- 通过 API 注册人脸库并执行人脸识别
- 在多个识别后端之间按配置切换部署
- 搭建基于向量数据库的人脸检索服务

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L7: IdentiFaceCore هو نظام شامل ومتقدم للتعرف على الوجوه مصمم خصيصاً للتطبيقات عالية الأداء والدقة. يوفر النظام إمكانية 
> L11: - **التبديل الديناميكي**: إمكانية التبديل بين InsightFace و DeepFace دون إعادة تشغيل النظام
> L17: - **API RESTful**: واجهة برمجة تطبيقات شاملة وسهلة الاستخدام

## 星数曲线

```mermaid
xychart-beta
    title "Alqudimi/IdentiFaceCore 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-09"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-04 18 → 2026-12-09 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e5cfb5c3e9f1` · [字段定义](../../DATASET.md)*
