# Bes-js/nsfwhub

⭐ 88 · TypeScript · GPL-3.0 · 推送 2026-11-30 · [GitHub](https://github.com/Bes-js/nsfwhub) · [官网](https://www.npmjs.com/package/nsfwhub) · 个人维护

**Node.js/Deno/Bun 开发者调用 NSFW Hub 图片与 GIF API 的零依赖客户端**

一个无依赖的 JavaScript/TypeScript 客户端库，封装 NSFW Hub 的成人图片与 GIF HTTP API：提供按分类方法名调用、运行时传分类名、自定义客户端默认配置（endpoint/超时/HTTP 版本）、AbortSignal 取消请求，以及六类错误码的错误处理。附带完整 TypeScript 类型声明与编辑器文档。运行环境要求 Node.js 20.19+、Bun 1.1.29+ 或 Deno 2（npm: 导入）。上游 API 返回显式成人内容，内容可用性取决于上游服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 零依赖，支持 Node.js 20.19+/Bun 1.1.29+/Deno 2 三种运行时
- 内置 TypeScript 类型声明（NsfwCategory、NsfwResponse 等）
- 可配置 endpoint、超时、HTTP/1.1 与 HTTP/2 传输，支持 AbortSignal 取消
- 结构化错误码（HTTP_ERROR/TIMEOUT/NETWORK_ERROR 等）供程序化处理

## 适用场景

- 在 Node.js 应用中按分类获取成人图片与 GIF 的 URL
- 用 TypeScript 项目获得完整类型提示调用该 API
- 对请求超时、限流（429）、网络失败做自定义错误处理

## 场景标签

 · 领域:网络请求/内容获取客户端库

## 证据(README 行号)

> L9:  A dependency-free JavaScript and TypeScript client for the NSFW Hub image and GIF API.
> L16: The upstream API serves explicit adult content.
> L65: |`Nsfw.gif(options?)`|Request a known category by method name.|

## 星数曲线

```mermaid
xychart-beta
    title "Bes-js/nsfwhub 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-25", "2026-12-26"]
    y-axis "stars" 82 --> 89
    line [83, 84, 85, 86, 87, 88, 88]
```

2026-12-02 83 → 2026-12-26 88（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `7c937b856ce9` · [字段定义](../../DATASET.md)*
