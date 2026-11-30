# xuemian168/kuno

⭐ 79 · TypeScript · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/xuemian168/kuno) · [官网](https://qut.edu.kg/) · 个人维护 · 中文 README

**面向博主的自托管多语言博客 CMS（Go + Next.js + Docker）**

前后端分离的全栈博客系统：Go 后端提供 API 与 SQLite 存储，Next.js 前端负责展示，通过 Docker 镜像部署，支持蓝绿发布（停机 <2s）、健康检查与失败自动回滚。内容侧提供带实时预览和 Mermaid 图的 Markdown 编辑器、分类标签管理、管理后台、站点品牌定制与使用统计；国际化基于 next-intl 覆盖 70+ 语言界面。首次访问进入安装向导，通过服务器日志中的一次性 setup code 领取管理员账号；密码找回需以 RECOVERY_MODE 环境变量重启容器，期间停止对外服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 70+ 语言 i18n 界面（next-intl）
- 蓝绿部署与健康检查自动回滚（停机 <2s）
- SEO 支持 LLMs.txt 供 AI 搜索引擎读取
- 更新前自动保存 SQLite 快照，保留最近 5 份

## 适用场景

- 自托管一个多语言个人或团队博客
- 用 Docker 一键部署并配合 Watchtower 实现一键更新
- 通过管理后台管理分类、标签与站点品牌

## 场景标签

 · 领域:内容管理/博客系统

## 证据(README 行号)

> L7: **KUNO** /ˈkuːnoʊ/ — a lightweight, i18n-first CMS built with Go and Next.js. The name comes from "坤" (kūn, earth in
> L24: - SEO optimization with LLMs.txt support for AI search engines

## 星数曲线

```mermaid
xychart-beta
    title "xuemian168/kuno 星数(近 4 点)"
    x-axis ["2026-10-28", "2026-11-08", "2026-11-15", "2026-11-30"]
    y-axis "stars" 78 --> 81
    line [79, 80, 79, 79]
```

2026-10-28 79 → 2026-11-30 79（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `59698b1dd44c` · [字段定义](../../DATASET.md)*
