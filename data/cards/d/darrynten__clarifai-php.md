# darrynten/clarifai-php

⭐ 25 · PHP · MIT · 推送 2026-12-05 · [GitHub](https://github.com/darrynten/clarifai-php) · 个人维护

**PHP 开发者接入 Clarifai 视觉识别 API 的客户端库**

非官方的 Clarifai PHP 客户端，基于 Guzzle 通信、OAuth2 认证，要求 PHP 7.0+。覆盖 Inputs（添加/查询/删除，支持 URL、本地路径、base64 字节、概念、元数据、裁剪）、Models（创建/训练/预测/概念管理）、搜索（按概念/元数据/反向图/URL）、分页与 Patch 操作，批量添加上限 128 条。作者声明为进行中的项目，批量请求与多语言功能尚未完成，结构参照官方 JS 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 覆盖 Inputs/Models/Searches/Pagination/Patching 等接口操作
- 支持 URL、本地路径与 base64 三种图像输入方式
- 框架无关的缓存支持，通信基于 Guzzle
- 声明 100% 单元测试覆盖

## 适用场景

- 在 PHP 项目中调用 Clarifai 做图像识别预测
- 用自有图片和概念训练定制视觉模型
- 按概念、元数据或反向图检索已上传的图像库

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L9: Clarifai API client for PHP
> L11: This is a 100% fully unit tested and (mostly) fully featured unofficial PHP
> L82: Access is handled via oauth2.

## 星数曲线

```mermaid
xychart-beta
    title "darrynten/clarifai-php 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-10 25 → 2026-12-12 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `39abc7f7f8b6` · [字段定义](../../DATASET.md)*
