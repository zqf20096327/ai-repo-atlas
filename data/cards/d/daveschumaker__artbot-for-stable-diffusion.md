# daveschumaker/artbot-for-stable-diffusion

⭐ 187 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/daveschumaker/artbot-for-stable-diffusion) · [官网](https://tinybots.net/artbot) · 个人维护

**AI Horde 分布式图像生成集群的网页前端客户端**

为 AI Horde（原 Stable Horde）分布式集群提供的非官方 Web 前端，用户向志愿者捐赠的 GPU 集群提交 Stable Diffusion 图像生成请求并获取结果。基于 Next.js 与 TypeScript 构建，使用 IndexedDB 和 LocalStorage 在浏览器本地私密存储生成的图像；支持将同 prompt/模型的图片合并为批量请求（每请求最多 20 张），设置中可配置 API key 以获得更快生成速度。提供开发与生产（PM2）两种运行方式。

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

- 通过 AI Horde 分布式集群提交图像生成请求
- 浏览器本地（IndexedDB/LocalStorage）存储生成图像
- 同 prompt/模型图片合并批量请求，单请求最多 20 张
- Next.js + TypeScript 构建，提供开发与 PM2 生产部署方式

## 适用场景

- 无需本地 GPU，通过分布式集群生成图像
- 在浏览器中私密管理和浏览生成的图片
- 自托管 ArtBot Web 服务供自己或他人使用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L11: ArtBot is an unofficial front-end web client designed for interacting with the AI Horde (formerly Stable Horde) dis
> L13: ArtBot is built using Next.js 16 and Typescript. It with was created as a side project in order to experiment with 

## 星数曲线

```mermaid
xychart-beta
    title "daveschumaker/artbot-for-stable-diffusion 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 186 --> 188
    line [187, 187]
```

2026-11-26 187 → 2026-12-25 187（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `331e67fd2a3f` · [字段定义](../../DATASET.md)*
