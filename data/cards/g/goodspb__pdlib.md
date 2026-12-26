# goodspb/pdlib

⭐ 88 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/goodspb/pdlib) · 个人维护

**给 PHP 开发者提供 dlib 人脸检测/关键点/识别/聚类能力的扩展**

封装 dlib 的 PHP 扩展（PHP 7.4+，依赖 dlib 19.13+ 共享库），提供五项功能：HOG 与 CNN 两种人脸检测、68/5 点人脸关键点检测、深度人脸识别（输出 128D 描述子）、以及对 dlib chinese_whispers 的原始聚类访问。通过 PIE 官方安装器或源码 phpize 编译安装，本机编译需编译器、pkg-config 与 PHP 开发文件；CNN 检测对 CPU/内存开销大，README 建议 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HOG 与 CNN 两种人脸检测接口，CNN 路径可用 GPU
- 人脸关键点检测支持 5 点与 68 点模型
- 深度人脸识别生成 128D 面部描述子
- 暴露 dlib chinese_whispers 聚类函数

## 适用场景

- 在 PHP 项目中对图片做人脸检测与关键点定位
- 提取人脸 128D 描述子用于人脸识别
- 结合 chinese_whispers 做人脸聚类

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L1: # PDlib - A PHP extension for Dlib
> L163: Basically, if you just quickly want to get from your image to 128D descriptor of faces in image,
> L250: - [x] 1.Face Detection

## 星数曲线

```mermaid
xychart-beta
    title "goodspb/pdlib 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 76 --> 89
    line [77, 84, 88]
```

2026-12-24 77 → 2026-12-26 88（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9b467519afd4` · [字段定义](../../DATASET.md)*
