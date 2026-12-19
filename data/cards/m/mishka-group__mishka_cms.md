# mishka-group/mishka_cms

⭐ 40 · Elixir · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/mishka-group/mishka_cms) · [官网](https://mishka.tools/cms) · 组织维护

**多租户实时 CMS：一次安装运行多站点，带可视化建页**

基于 Elixir、Phoenix LiveView 与 Ash 框架的开源实时 CMS，一次安装可为多个品牌/客户运行独立站点（各自域名、语言、用户与内容）。页面、布局与组件存于数据库并在运行时编译，发布无需重新部署；提供可视化画布编辑器、草稿与版本回滚、SEO 元数据、多语言路由、权限体系及 JSON:API/Headless 输出。AI 部分为编辑器内置 Assistant，通过自写 Elixir 模块接入自定义模型，支持撤销其编辑；迁移扩展支持从 WordPress 导入（先 dry run）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一次安装运行多个站点，每个站点独立域名/语言/内容
- 可视化页面构建器：画布拖放、就地编辑、多屏预览
- 页面存数据库并在运行时编译，发布无需重新部署
- 编辑器 Assistant 可通过自定义 Elixir 模块接入自有模型

## 适用场景

- 用一套安装为多个客户/品牌分别建站管理
- 浏览器内可视化搭页面并即时发布，无需重新部署
- 将现有 WordPress 站点迁移到 Elixir CMS
- 通过插件事件系统扩展博客、文档、支付等模块

## 场景标签

 · 领域:网站建设/CMS

## 证据(README 行号)

> L13: Mishka CMS is an open source real-time CMS built on Elixir, Phoenix LiveView and the Ash framework. You build pages
> L31: - 🤖 **Bring your own AI model**: connect a model to the editor's Assistant with one Elixir module, and undo its edi

## 星数曲线

```mermaid
xychart-beta
    title "mishka-group/mishka_cms 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 29 --> 41
    line [30, 31, 33, 34, 36, 37, 38, 39, 40]
```

2026-11-20 30 → 2026-12-19 40（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `876a72d10c68` · [字段定义](../../DATASET.md)*
