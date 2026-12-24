# goodspb/pdlib

⭐ 77 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/goodspb/pdlib) · 个人维护

**PHP 开发者的 dlib 绑定：人脸检测、关键点、识别与聚类**

将 dlib C++ 库封装为 PHP 扩展，使 PHP 代码可直接调用人脸检测（HOG 与 CNN 两种方式）、人脸关键点检测、128 维人脸描述符提取，以及基于 chinese_whispers 的聚类。要求 Dlib 19.13+、PHP 7.4+ 与 C++17 编译器，通过 PIE 安装器或 phpize 源码编译安装，编译需较多内存（建议 -j1）。模型文件需另行从 dlib 网站获取，CNN 检测方式对 CPU/内存要求高且建议 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 PHP 中提供 HOG 与 CNN 两种人脸检测接口
- 人脸关键点检测（函数式与类式两种用法）
- 提取 128 维人脸描述符用于识别
- 暴露 dlib 的 chinese_whispers 聚类函数

## 适用场景

- 在 PHP 项目中检测照片中的人脸位置
- 提取人脸描述符并聚类人脸库
- 给已有人脸框添加关键点定位

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L184: - [x] 1.Face Detection
> L186: - [x] 3.Deep Face Recognition


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6e5a916756d5` · [字段定义](../../DATASET.md)*
