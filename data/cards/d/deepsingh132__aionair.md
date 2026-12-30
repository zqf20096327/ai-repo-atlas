# deepsingh132/aionair

⭐ 52 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/deepsingh132/aionair) · [官网](https://aionair.vercel.app) · 个人维护

**AI 播客 SaaS 平台：文本转多语音播客与图像生成**

基于 Next.js/TypeScript/Convex 构建的播客平台：用户输入文本后经多语音 TTS 转为播客音频，并生成播客封面图，提供首页热点、发现页、搜索、创建页、个人资料页、播放器与收听统计、转录文本展示。鉴权使用 Clerk，支付与订阅使用 Stripe（README 给出测试卡流程），验证使用 Zod。部署方式为源码 npm 运行或 Docker Hub 镜像；运行需自行配置 Convex、Clerk、OpenAI、Stripe 的密钥。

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

- 文本转音频支持多种 AI 语音选项
- 生成播客封面图像并提供预览
- 持久化播放器、快进/快退、静音控制
- 提供 Docker Hub 镜像与源码两种运行方式

## 适用场景

- 把文字内容转成多语音播客发布
- 搭建带订阅付费的播客站点
- 浏览、搜索并收听他人创建的播客

## 场景标签

`语音合成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L35: A cutting-edge AI SaaS platform that enables users to create, discover, and enjoy podcasts with advanced features l
> L59: 👉 **Podcast Creation Page**: Facilitates podcast creation with text-to-speech conversion, AI-generated images, and 

## 星数曲线

```mermaid
xychart-beta
    title "deepsingh132/aionair 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-12-28 52 → 2026-12-30 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9f7fdb359b6d` · [字段定义](../../DATASET.md)*
