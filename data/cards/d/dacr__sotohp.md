# dacr/sotohp

⭐ 44 · Scala · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/dacr/sotohp) · 个人维护

**AI 辅助的海量照片管理器：人脸识别、标注与检索**

面向私人家庭网络的照片管理软件，可对数十万张照片进行管理、标注与搜索。核心机制：照片目录只读不动、原始目录结构保持不变，用缓存存放缩略图与预计算结果，LMDB 数据库保存元数据与人脸、物体检测、图像分类记录；可选 Elasticsearch/OpenSearch 做搜索引擎。提供 REST API 与两套 Web 界面（移动/桌面版与经典版），支持按需启动人脸识别与聚类、AI 生成图注，写入操作由 PIN 码写锁保护，并支持 Keycloak RBAC（默认关闭）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人脸检测、识别与聚类，可按需通过设置或 CLI 触发
- 只读照片目录 + 缓存 + LMDB 元数据库的架构
- 可选 Elasticsearch/OpenSearch 搜索引擎与可视化仪表盘
- PIN 码写锁（限速/锁定策略）与可选 Keycloak RBAC

## 适用场景

- 在家庭网络中管理十几万张家庭照片并按人物检索
- 为已有目录结构的老照片库补充人物、地点、关键词元数据
- 在地图与时间线上浏览照片并制作幻灯片

## 场景标签

`人脸识别` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: A software to easily and quickly manage, annotate and search a huge number of photos.
> L23: - Cache is used for pre-computed photos, miniatures, people's faces, detected objects, ...
> L40: - ⚠️ keep in mind that this software is currently designed for use in **private home network**,

## 星数曲线

```mermaid
xychart-beta
    title "dacr/sotohp 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-12-03 44 → 2027-01-02 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `3ad0baabf42a` · [字段定义](../../DATASET.md)*
