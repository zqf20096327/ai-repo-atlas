# serengil/deepface

⭐ 23,846 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/serengil/deepface) · [官网](https://www.youtube.com/watch?v=WnUVYQP4h44&list=PLsS_1RYmYQQFdWqxQggXHynP1rqaYXv_E) · 个人维护

**Python 人脸识别与人脸属性分析库：一行代码完成验证与检测**

封装多个人脸识别模型（VGG-Face、FaceNet、ArcFace、Buffalo_L 等）的混合框架，覆盖检测、对齐、表示、验证全流程；提供 verify/find/analyze/represent 等函数，支持年龄、性别、表情、种族属性预测与反欺骗检测。可在 ONNX Runtime、TensorFlow 或 PyTorch 后端上运行，支持数据库后端（pgvector、milvus、pinecone 等）的大规模检索，并提供 REST/gRPC API、Docker 部署与 MCP Server。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 7,94 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 安装:pypi 包 `deepface` 月下载 74,752
- 平台:— · 协议:MCP

## 能力要点

- 封装 10 个人脸识别模型与 10 种检测对齐后端，单行函数调用
- 数据库后端人脸检索（postgres、milvus、qdrant、pinecone 等）与近似最近邻
- REST/gRPC API 与 Docker 脚本部署，支持实时视频流分析
- 可作 MCP Server 供 Claude 等 AI 助手调用

## 适用场景

- 两张照片判断是否为同一人
- 在图库中检索输入人脸的身份
- 从图像或摄像头流中分析年龄、性别、表情属性
- 通过 Claude Desktop 用自然语言调用验证/分析人脸

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L11: DeepFace is a lightweight face recognition and facial attribute analysis (age, gender, emotion and race) framework 
> L13: A modern face recognition pipeline consists of 5 common stages: detect, align, normalize, represent and verify. Whi
> L76: **Facial Attribute Analysis** - `Demo`

## 星数曲线

```mermaid
xychart-beta
    title "serengil/deepface 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 23750 --> 23854
    line [23758, 23764, 23768, 23771, 23773, 23780, 23784, 23789, 23791, 23796, 23799, 23802, 23815, 23821, 23817, 23819, 23820, 23821, 23827, 23831, 23834, 23843, 23846]
```

2026-12-02 23,758 → 2027-01-01 23,846（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1636726217de` · [字段定义](../../DATASET.md)*
