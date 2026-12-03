# handplant/craftcms-lazy-starter-kit

⭐ 42 · Twig · MIT · 推送 2026-12-01 · [GitHub](https://github.com/handplant/craftcms-lazy-starter-kit) · [官网](https://craft-kit.dev) · 个人维护

**面向机构与开发者的 Craft CMS 5 网站启动模板**

一个 Craft CMS 5 脚手架项目，围绕 entries 架构组织内容建模，内置 Vite 资产流程、Tailwind CSS v4、Datastar 超媒体交互示例（搜索、博客、地图、Todo）、DDEV 本地开发环境、SEOMate SEO 配置以及演示数据库与内容。AI 相关部分为 LLM Ready 插件：可暴露 llms.txt 并支持在 URL 后追加 .md 返回页面的 Markdown 版本；另有 aiGenerated 资产标记开关。要求宿主机安装 Docker、DDEV 与 Git，PHP/Composer/Node 命令均通过 DDEV 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 DDEV + Vite 本地开发环境，克隆后导入演示数据库即可运行
- Datastar 服务端渲染响应式 UI 示例（SSE、signals、DOM morphing）
- LLM Ready 插件支持 llms.txt 与 URL 追加 .md 输出 Markdown
- Demo 内容含页面、博客、搜索、地图与 UI 区块

## 适用场景

- 为 Craft CMS 项目快速搭建一个可运行的基础工程
- 学习用 Datastar 做无独立前端应用的超媒体交互
- 让网站内容以 Markdown/llms.txt 形式供 LLM 读取

## 场景标签

 · 领域:Web 开发/CMS

## 证据(README 行号)

> L3: CraftCMS Lazy is a Craft CMS 5 starter kit for building fast, maintainable, server-rendered websites with Vite,
> L58: The LLM Ready plugin can expose `llms.txt` and entry pages as clean Markdown by appending `.md` to URLs.
> L92: - Docker

## 星数曲线

```mermaid
xychart-beta
    title "handplant/craftcms-lazy-starter-kit 星数(近 4 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-12-03"]
    y-axis "stars" 40 --> 43
    line [42, 41, 42, 42]
```

2026-10-31 42 → 2026-12-03 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `09e197bba471` · [字段定义](../../DATASET.md)*
