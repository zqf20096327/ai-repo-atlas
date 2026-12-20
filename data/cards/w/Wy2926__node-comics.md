# Wy2926/node-comics

⭐ 21 · TypeScript · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/Wy2926/node-comics) · [官网](https://comics.nodelane.net/) · 个人维护 · 中文 README

**给漫画读者提供阅读与图片翻译的浏览器插件**

面向 Chrome、Edge、Firefox 的漫画阅读与图片翻译浏览器插件，支持从已适配网站、本地文件、Google Drive 和 OPDS 导入漫画，提供书架管理、离线缓存与阅读进度恢复。翻译可选用官方服务、浏览器本机处理或自建 manga-translator-ui 三种途径。本仓库为插件端，可独立构建，通过 HTTP 连接独立仓库中的后端、官网、管理后台与计算节点。开发要求 Node.js 22.12+，采用 GPL-3.0-only 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持网站、本地文件、Google Drive、OPDS 四类漫画来源
- 翻译可选官方服务、浏览器本机处理或自建 manga-translator-ui
- 提供书架、离线缓存与阅读进度恢复
- 构建产物为 Chrome MV3 格式扩展

## 适用场景

- 在浏览器里阅读并翻译没有中文版的漫画网站
- 把本地漫画文件夹导入浏览器阅读并离线缓存
- 通过 Google Drive 同步自己的漫画库

## 场景标签

`OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: Chrome、Edge、Firefox 漫画阅读与图片翻译插件。支持本地文件、Google Drive、OPDS 和已适配网站，提供书架、离线缓存与阅读进度恢复。翻译可选官方服务、浏览器本机处理或自建 manga-translato
> L25: - 后端、官网和管理后台：独立仓库 `node-comics-backend`；计算节点与引擎：`node-comics-compute`。本仓库可独立构建，通过 HTTP 协议连接服务。

## 星数曲线

```mermaid
xychart-beta
    title "Wy2926/node-comics 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-20"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-21 20 → 2026-12-20 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `7dee2ffbb140` · [字段定义](../../DATASET.md)*
