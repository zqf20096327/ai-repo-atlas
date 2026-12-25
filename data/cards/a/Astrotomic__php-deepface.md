# Astrotomic/php-deepface

⭐ 58 · PHP · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Astrotomic/php-deepface) · [官网](https://github.com/serengil/deepface) · 组织维护

**让 PHP 应用调用 Python DeepFace 做人脸识别与分析的适配器**

面向 PHP 开发者的 DeepFace Python 框架适配层：实例化 DeepFace 类后自动探测本地 Python 可执行文件（也可手动指定路径），将人脸检测对齐、1:1 验证、数据库身份查找、CNN 向量嵌入及年龄/性别/表情/种族属性分析等调用代理到 Python 侧。前提是先通过 pip 安装 deepface>=0.0.105；PHP 侧经 Composer 安装，代码以 MIT 许可发布，并附 Treeware 植树倡议。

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

## 能力要点

- 封装 verify/find/represent/analyze 等人脸识别与分析接口
- 自动探测本地 Python 可执行文件，支持指定具体 Python 路径
- 支持 VGGFace 等多种 FaceRecognitionModel 枚举构建模型
- 经 Composer 安装，MIT 许可，附 Treeware 植树倡议

## 适用场景

- 在 PHP 项目中做人脸 1:1 验证与人脸库身份查找
- 提取人脸图像的向量嵌入用于自建检索
- 分析照片中的年龄、性别、表情与人种属性

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L17: Welcome to PHP DeepFace, a powerful face recognition and facial attribute analysis package for PHP. With PHP DeepFa
> L76: $deepface->verify(

## 星数曲线

```mermaid
xychart-beta
    title "Astrotomic/php-deepface 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-17", "2026-12-25"]
    y-axis "stars" 56 --> 59
    line [57, 58, 58]
```

2026-11-26 57 → 2026-12-25 58（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `5933bbaa08d4` · [字段定义](../../DATASET.md)*
