# sinhong2011/minikyu

⭐ 10 · TypeScript · MIT · 推送 2026-09-12 · [GitHub](https://github.com/sinhong2011/minikyu) · [官网](https://minikyu-web.pages.dev/) · 个人维护 · 中文 README

**面向 Miniflux 用户的现代桌面 RSS 阅读客户端**

基于 Tauri v2、React 19 与 TypeScript 构建的 Miniflux 客户端，一套代码同时产出桌面应用（macOS/Windows/Linux）与可自托管的 PWA。本身不含抓取与存储，需连接运行中的 Miniflux 实例作为后端，提供订阅分类管理、OPML 导入导出、内置播客播放器、命令面板、专注/禅模式、多语言界面、手势操作、S3/WebDAV 偏好云同步，以及基于 LLM 的文章翻译（可配置 provider）。部署方式包括源码构建、Netlify/Vercel/Cloudflare 一键部署与 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套代码同时产出桌面应用与可安装 PWA，覆盖手机端布局
- 内置 LLM 文章翻译，provider 可配置
- 支持 OPML 导入导出、播客播放、S3/WebDAV 云同步
- 提供 Docker（nginx 代理 /miniflux-api/）与 Netlify/Vercel/Cloudflare 部署

## 适用场景

- 为自己自托管的 Miniflux 服务搭配桌面/手机阅读界面
- 通过浏览器 PWA 在手机上阅读 RSS 与收听播客
- 多设备间同步阅读器偏好设置
- 阅读外文文章时调用 LLM 翻译

## 场景标签

 · 领域:效率工具/阅读器

## 证据(README 行号)

> L10: A modern, beautiful client for Miniflux — the minimalist and opinionated RSS reader. Built with **Tauri v2**, **Rea
> L14: > **Note:** Minikyu requires a running Miniflux instance (self-hosted or cloud) as its backend. Miniflux handles fe
> L31: - 🌏 **AI Translation** - LLM-powered article translation with configurable providers

## 星数曲线

```mermaid
xychart-beta
    title "sinhong2011/minikyu 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7c6d7ad26dc7` · [字段定义](../../DATASET.md)*
