# cosmicjs/cosmic-sdk-js

⭐ 18 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/cosmicjs/cosmic-sdk-js) · [官网](https://www.cosmicjs.com/docs) · 组织维护

**Cosmic 无头 CMS 的官方 JavaScript/TypeScript 客户端**

Cosmic 是一个带管理面板的无头 CMS，本包为其官方 TypeScript 客户端：零运行时依赖，可在 Next.js、Node.js 18+ 和浏览器中运行。功能覆盖对象查询（分页、排序、深度解析、缓存）、增删改与批量操作（单次最多 25 条）、媒体库管理与 imgix 图片 URL、内容模型与修订版本管理。AI 部分通过 cosmic.ai 接口生成文本（支持流式）、图片、视频、音频，生成文件存入媒体库并返回 CDN URL；文本、图片、音视频生成均需 writeKey，认证支持项目 token 与短时效 token 交换机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TypeScript 客户端，零运行时依赖，支持 Next.js/Node 18+/浏览器
- 对象 CRUD 与批量操作（单次最多 25 条，各操作独立成败）
- AI 接口支持生成文本（含流式）、图片、视频、音频，产出存入媒体库
- 项目 token 与 token 交换端点支持细粒度、短时效授权

## 适用场景

- 在 Next.js 站点中读取和渲染 Cosmic 内容
- 用脚本批量增删改 CMS 对象与管理媒体文件
- 通过 writeKey 调用文本/图片/音视频生成接口

## 场景标签

 · 领域:内容管理/CMS 工具

## 证据(README 行号)

> L21: Cosmic is a headless CMS with a dashboard for creating content and an API for delivering it to any website or appli
> L267: Generate text, images, video, and audio. Requires a `writeKey`. [see docs]

## 星数曲线

```mermaid
xychart-beta
    title "cosmicjs/cosmic-sdk-js 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-24 18 → 2026-12-23 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f974a41afad9` · [字段定义](../../DATASET.md)*
