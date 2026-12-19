# SchBenedikt/face

⭐ 33 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/SchBenedikt/face) · [官网](https://dev.to/techtech/face-recognition-system-that-actually-works-453e) · 个人维护

**本地人脸检测与人脸搜索工具：在自己的照片集中查找人物**

本地运行的 Streamlit 应用：导入有授权的照片后，用 Buffalo_L 嵌入（RetinaFace 优先、对齐裁剪）检测人脸并建立本地索引，以余弦相似度排名回答「某个人出现在哪些照片」，阈值可调（Balanced/High Precision/High Recall 预设）。不搜索公共网页，结果需人工复核；明确提示相似人脸可能产生误报、分数不是身份证明。附带年龄/性别/情绪/族裔的实验性估计功能，输出为合成肖像演示模式与文档评测数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Buffalo_L 嵌入 + 余弦排名的人脸搜索，阈值预设可调
- 可复用的 face_service 库与 HTTP 服务（face-search-service）供其他应用调用
- 备份/迁移用可携带 ZIP，隐私设置可永久删除本地索引与衍生数据
- 授权网页导入带 robots.txt、每主机限额与来源记录

## 适用场景

- 在个人照片集中查找某个人物出现的所有照片
- 为相似未命名面孔分组并命名管理
- 以库或 HTTP 服务形式为其他应用提供人脸识别能力
- 全程离线处理含生物特征数据的照片

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L18: > **What is this?** You import photos you are authorized to process. The app
> L84: - **Face search** with Buffalo_L embeddings (RetinaFace-first, aligned
> L137: - By default the app runs **only on this computer** (`127.0.0.1`) – locally

## 星数曲线

```mermaid
xychart-beta
    title "SchBenedikt/face 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-12-03", "2026-12-13", "2026-12-16", "2026-12-19"]
    y-axis "stars" 27 --> 33
    line [28, 29, 30, 31, 32, 32]
```

2026-11-20 28 → 2026-12-19 32（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8f496f06dfe3` · [字段定义](../../DATASET.md)*
