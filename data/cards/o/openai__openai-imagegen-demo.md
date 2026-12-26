# openai/openai-imagegen-demo

⭐ 102 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/openai/openai-imagegen-demo) · 组织维护

**拍照生成多风格人像图的 Next.js 演示应用，调用 OpenAI Image API**

OpenAI 官方提供的 Next.js 照相亭示例应用：用户拍摄或上传人像照片后，通过 OpenAI Image API 的 /images/edits 接口生成最多 4 种风格的图像，支持流式输出部分生成结果、单风格失败重试、模型与复杂度选择，默认使用 GPT Image 2.6 Sunburst 模型。面向想了解图像生成 API 用法的开发者，需自备 OpenAI API key，API key 保留在服务端，应用本身无用户鉴权与支出限额，公开部署需自行加访问控制。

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

- 调用 OpenAI Image API (/images/edits) 生成多风格人像图
- 支持流式部分图像生成与失败风格单独重试
- GPT Image 2.6 Sunburst/Flare 模型选择器与 low/medium/high 复杂度选项
- 内置 Biome/Playwright/GitHub Actions 测试与格式检查流程

## 适用场景

- 拍照或上传人像后一键生成多种风格图像
- 作为示例了解 OpenAI Image API 的流式编辑用法
- 基于该模板定制自己的风格预设与图像应用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: Capture or upload a portrait and create several styles with the OpenAI Image API. The demo defaults to **GPT Image 2
> L23: - Integration with the OpenAI Image API
> L34: - OpenAI Image API (`/images/edits`)

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-imagegen-demo 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 96 --> 103
    line [97, 98, 100, 101, 102, 102]
```

2026-11-27 97 → 2026-12-26 102（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `59f8e023dbae` · [字段定义](../../DATASET.md)*
