# dacr/sotohp

⭐ 44 · Scala · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/dacr/sotohp) · 个人维护

**AI 驱动的海量照片管理：人脸识别、标注与搜索**

面向家庭场景的照片管理软件，声称处理 15 万张照片、24 万张人脸的量级。原则是不改动照片目录本身，只读扫描原目录，用缓存存放缩略图/人脸/检测对象等预计算结果，用 LMDB 数据库管理描述、关键词、地点等元数据。提供 Web 界面与 REST API，支持幻灯片、时间线浏览、人脸管理与识别、事件管理、地图查看等；人脸识别与聚类可从设置或 CLI 按需启动。设计用于家庭内网，建议勿直接暴露公网，可选启用 Keycloak RBAC，支持 NixOS 服务与 Docker 部署。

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

- 只读原目录 + 缓存预计算 + LMDB 元数据存储的架构
- 自动化人脸识别、人脸/照片特征聚类（设置或 CLI 按需触发）
- Web 界面与 REST API：时间线、地图、事件、人脸管理
- 写入锁 PIN 机制与可选 Keycloak RBAC

## 适用场景

- 管理家庭十几年积累的大批量照片并按人脸找人
- 在家庭内网自托管照片库并保留原目录结构
- 为照片批量补充地点、日期、关键词等元数据

## 场景标签

`人脸识别` `图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: A software to easily and quickly manage, annotate and search a huge number of photos.
> L11: My favorite features are, of course, the diaporama, but also **people face identification**, **location fix**, **AI
> L44: - automated face recognition, face and photo clustering are started on demand from the settings

## 星数曲线

```mermaid
xychart-beta
    title "dacr/sotohp 星数(近 2 点)"
    x-axis ["2026-11-07", "2026-12-07"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-07 44 → 2026-12-07 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6a92b2aa4493` · [字段定义](../../DATASET.md)*
