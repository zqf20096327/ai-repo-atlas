# dacr/sotohp

⭐ 44 · Scala · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/dacr/sotohp) · 个人维护

**面向海量家庭照片的管理工具：人脸识别、AI 描述与检索**

以 Docker 应用形式发布的照片管理软件，设计目标是管理十万级照片：保持用户原有照片目录结构不变、只做读取，通过缓存与 LMDB 数据库存储预计算的缩略图、人脸、检测对象与分类结果。提供 Web 界面与 REST API，支持时间线浏览、地点修正、人脸标注与聚类（按需运行推理任务）、AI captioning、可选 Elasticsearch/OpenSearch 检索，并带 PIN 码写锁定机制。文档提示定位于家庭内网使用，需自行配置反向代理才能对外暴露。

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

- 只读原始目录 + 缓存/LMDB 存储预计算结果的管理架构
- 按需运行的人脸识别与照片/人脸特征聚类（CLI 与设置入口）
- PIN 码写锁：所有写操作需解锁，含失败限速与密钥签名机制
- 可选 Elasticsearch/OpenSearch 检索引擎与 Keycloak RBAC（默认关闭）

## 适用场景

- 统一管理十几万张家庭照片并按人脸/人物检索
- 为旧照片做地点、日期、关键词与 AI 描述标注
- 家庭内网自建照片库，通过幻灯片与地图浏览分享

## 场景标签

`人脸识别` `图像视频处理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: A software to easily and quickly manage, annotate and search a huge number of photos.
> L44: - automated face recognition, face and photo clustering are started on demand from the settings
> L40: - ⚠️ keep in mind that this software is currently designed for use in **private home network**,

## 星数曲线

```mermaid
xychart-beta
    title "dacr/sotohp 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-25 44 → 2026-12-24 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9ee8d17e2bce` · [字段定义](../../DATASET.md)*
