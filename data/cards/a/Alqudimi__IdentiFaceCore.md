# Alqudimi/IdentiFaceCore

⭐ 18 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Alqudimi/IdentiFaceCore) · 个人维护

**可插拔后端的人脸识别 REST 引擎，一套接口切换多种库**

RESTful 人脸识别引擎：客户端提交 base64 图像，系统检测人脸、按关键点对齐并生成 512 维归一化嵌入向量，注册存入向量库、识别按阈值检索最近邻。识别后端可在 InsightFace、DeepFace 与内置离线 HaarFace 之间通过环境变量或运行时切换；存储支持 Milvus（生产规模）与本地 SQLite+NumPy（零配置），并自动回退。附带 API-key 认证、限流、基准测试、阈值调优（EER/ROC）与 11 个 REST 端点，MIT 许可，需 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种可插拔识别引擎（InsightFace/DeepFace/HaarFace）统一接口，可运行时切换
- Milvus 与本地 SQLite+NumPy 双存储后端，自动检测并回退
- 内置基准测试、阈值调优（EER/ROC/DET）与 FAR/FRR/F1 等评估指标
- Docker Compose 一键部署 Milvus + MinIO + etcd + API

## 适用场景

- 为应用搭建人脸注册与识别的 REST 服务
- 在无网络/无服务器环境离线运行人脸识别
- 针对自有数据集调优识别阈值并输出准确率报告

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Advanced Face Recognition System with Dynamic AI Library Switching**
> L24: 1. **Pluggable recognition engines.** InsightFace (ArcFace, top accuracy), DeepFace (FaceNet family), and a built-i
> L56: **The recognition flow in one paragraph:** a client sends a base64 image. The system decodes it, detects every face

## 星数曲线

```mermaid
xychart-beta
    title "Alqudimi/IdentiFaceCore 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-29"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-04 18 → 2026-12-29 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `dbadf78685e1` · [字段定义](../../DATASET.md)*
