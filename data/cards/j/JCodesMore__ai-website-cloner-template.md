# JCodesMore/ai-website-cloner-template

⭐ 41,484 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/JCodesMore/ai-website-cloner-template) · [官网](https://dsc.gg/jcodesmore) · 组织维护

**给 AI 编码代理一键复刻任意网站的 Next.js 模板**

这是一个配合 AI 编码代理使用的项目模板：用户向代理提供 URL，代理执行内置的 /clone-website 技能，按 Map→Observe→Build→Compare 四步将目标网站复刻为可编辑的 Next.js 应用。支持桌面/移动页面检视、资源与字体提取、交互实现与截图比对。明确声明不用于钓鱼、冒充或违反目标网站服务条款的用途。运行需 Node.js 24+ 与一个受支持的 AI 编码代理，支持 npm 与 docker compose 两种运行方式。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 13.0 天,年发版 10,13 位贡献者
- 涨星:近 1 天 **+76**(自 20261016 起算)

## 能力要点

- /clone-website 技能四步流程：映射路由、检视页面、构建组件、比对修复
- 支持 Claude Code、Codex CLI、OpenCode、Cursor 四个代理平台
- Framer 页面与动效网站提供专项检视指引，产出含路由映射与对比截图
- 提供 npm 脚本（dev/build/lint/typecheck）与 docker compose 运行方式

## 适用场景

- 把 WordPress/Webflow/Squarespace 上的自有站点迁移为 Next.js 代码库
- 源码丢失但站点仍在线时找回可维护代码
- 通过复刻真实站点学习其布局、动画与响应式实现

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Give your AI coding agent a URL and watch it recreate the website as a clean Next.js app.
> L48: /clone-website https://example.com

## 星数曲线

```mermaid
xychart-beta
    title "JCodesMore/ai-website-cloner-template 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 39612 --> 41654
    line [39782, 39821, 39877, 39955, 40038, 40163, 40235, 40482, 40607, 40697, 40778, 40849, 40956, 41007, 41037, 41071, 41094, 41141, 41167, 41253, 41303, 41321, 41343, 41385, 41410, 41445, 41484]
```

2026-11-26 39,782 → 2026-12-25 41,484（+1,702）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `96df72666070` · [字段定义](../../DATASET.md)*
