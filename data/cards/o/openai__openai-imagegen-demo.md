# openai/openai-imagegen-demo

⭐ 97 · TypeScript · MIT · 推送 2026-11-05 · [GitHub](https://github.com/openai/openai-imagegen-demo) · 组织维护

**OpenAI Image API 的 Next.js 大头贴风格图生成演示应用**

一个基于 Next.js（App Router）的大头贴演示应用：用户拍摄或上传人像，通过 OpenAI Image API 的 `/images/edits` 编辑接口生成多种风格图像，可选择 GPT Image 2.6 Sunburst/Flare（默认 Flare）与 GPT Image 2 等模型，支持流式部分图像生成与失败重试。需自备 OpenAI API key，通过 npm 安装依赖并以开发服务器方式运行。MIT 许可，由 OpenAI 官方仓库提供。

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

- 调用 OpenAI Image API /images/edits 接口做多风格图像生成
- 支持流式部分图像生成与保留已完成图像的重试机制
- 模型选择器与复杂度（low/medium/high）可选
- 风格预设、模型选项、尺寸质量等均可在配置文件中自定义

## 适用场景

- 体验 OpenAI 图像生成 API 的流式编辑能力
- 作为 Next.js 集成 OpenAI Image API 的起步模板
- 拍摄或上传人像快速生成多种风格照片

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L8: This repo contains a simple photobooth demo built with Next.js that lets you capture or upload a portrait and create
> L20: - Integration with the OpenAI Image API

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-imagegen-demo 星数(近 10 点)"
    x-axis ["2026-10-26", "2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-28"]
    y-axis "stars" 86 --> 98
    line [87, 88, 90, 87, 92, 94, 95, 96, 97, 97]
```

2026-10-26 87 → 2026-11-28 97（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `3a59b9d473c0` · [字段定义](../../DATASET.md)*
