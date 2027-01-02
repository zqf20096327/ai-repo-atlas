# goodspb/pdlib

⭐ 95 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/goodspb/pdlib) · 个人维护

**PHP 扩展：封装 dlib 实现人脸检测、关键点与识别聚类**

将 dlib 的人脸能力以 PHP 扩展形式暴露：支持 HOG 与 CNN 两种人脸检测、5/68 点人脸关键点检测、128 维人脸描述符提取，并开放 dlib 的 chinese_whispers 聚类函数。模型文件从 dlib.net 获取，CNN 模型对 CPU/内存消耗高且建议配合 GPU。需 PHP 7.4+ 与 dlib 19.13+ 共享库，本机编译安装，提供 PIE 安装器、源码编译与 Dockerfile 三种途径；68 点模型的训练数据许可排除商用。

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

- 提供 HOG 与 CNN 两种人脸检测接口
- 提取 128 维人脸描述符用于识别
- 开放 dlib 的 chinese_whispers 聚类原始访问
- 支持 PIE 安装器、源码编译与 Dockerfile 安装

## 适用场景

- 在 PHP 项目中对图片做人脸检测与关键点标注
- 提取人脸描述符并做人脸聚类
- 为 Web 服务集成基于 dlib 的人脸识别流程

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L253: ## Features
> L167: Basically, if you just quickly want to get from your image to 128D descriptor of faces in image,
> L10: - PHP 7.4+ and its development files (`phpize`)

## 星数曲线

```mermaid
xychart-beta
    title "goodspb/pdlib 星数(近 7 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 76 --> 96
    line [77, 84, 88, 91, 93, 95, 95]
```

2026-12-24 77 → 2027-01-02 95（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `53d9d0432c2f` · [字段定义](../../DATASET.md)*
