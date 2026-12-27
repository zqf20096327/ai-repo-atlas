# mishka-group/mishka_cms

⭐ 41 · Elixir · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/mishka-group/mishka_cms) · [官网](https://mishka.tools/cms) · 组织维护

**面向多站点管理者的 Elixir/Phoenix 实时多租户 CMS**

基于 Elixir、Phoenix LiveView 与 Ash 框架构建的开源实时 CMS，一次安装运行多个网站，每个站点可配置独立域名、语言、用户与内容。页面通过浏览器内可视化编辑器搭建，发布无需重新部署；内容存于数据库并在运行时编译，支持草稿、版本恢复、多语言、SEO 字段、JSON:API headless 输出与插件事件系统。AI 部分为编辑器内 Assistant，用户通过编写一个 Elixir 模块接入自己的模型，并可撤销其编辑。提供 git clone 源码安装与 Docker demo 镜像，依赖 Elixir 1.20+、PostgreSQL 和 bun。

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

- 一次安装运行多站点：每站点独立域名、语言、用户与内容
- 浏览器内可视化页面编辑器，页面发布无需重新部署
- 草稿保存、版本历史恢复与链接审阅
- 编辑器 Assistant 可通过自写 Elixir 模块接入自有模型并撤销其编辑

## 适用场景

- 为多个品牌、客户或市场从一套系统运行多个网站
- 营销团队在浏览器里搭建并直接发布页面
- 从 WordPress 迁移站点内容
- 构建需要 headless JSON:API 的前后端分离站点

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: Mishka CMS is an open source real-time CMS built on Elixir, Phoenix LiveView and the Ash framework. You build pages
> L31: - 🤖 **Bring your own AI model**: connect a model to the editor's Assistant with one Elixir module, and undo its edi

## 星数曲线

```mermaid
xychart-beta
    title "mishka-group/mishka_cms 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 33 --> 42
    line [34, 36, 37, 38, 39, 40, 41, 40, 41, 41]
```

2026-11-28 34 → 2026-12-27 41（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8674e1f610ae` · [字段定义](../../DATASET.md)*
