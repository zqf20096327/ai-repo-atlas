# wkylin/pro-react-admin

⭐ 949 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/wkylin/pro-react-admin) · [官网](https://pro-react-admin.vercel.app/) · 个人维护 · 中文 README

**企业团队的可插拔 React 前端底座，支持 Vite/Webpack 双构建**

面向企业场景的 React 19 管理端参考实现：21 个 workspace 项目，同一份源码可用 Vite 8 或 Webpack 5 构建，提供多项目脚手架、微前端（shell + Remote）、组件库 wui-react 与 Storybook。内置租户登录、服务端授权、角色权限、事务审计，通过本地 Node + SQLite API 提供真实数据持久化，并配 183 个测试/规格文件与 18 项 CI 质量门禁。要求 Node.js >=22.22.2 与 pnpm >=11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 同一份源码支持 Vite 8 / Webpack 5 双构建器（BUILD_TOOL 切换）
- 多项目脚手架与微前端聚合构建，业务模块可插拔
- 租户隔离的本地 Node + SQLite API：登录、授权、持久化与事务审计
- Storybook 160 个 UI 条目与独立组件库 wui-react 发布流程

## 适用场景

- 为企业后台系统搭建可持续演进的前端工程底座
- 多团队并行开发多个管理端项目并聚合为微前端门户
- 需要租户隔离与角色权限的真实登录管理后台

## 场景标签

 · 领域:前端工程/企业应用开发

## 证据(README 行号)

> L5: **面向企业团队的可插拔 React 前端底座**：用契约、工程门禁和可运行的参考实现，把一次性后台页面沉淀为可持续演进的工程基础。
> L40: 基于 React 19、Ant Design 6、React Router 7、Zustand 5 和 TypeScript 6。线上项目概览和工程导览展示源码、验证命令与交付边界。

## 星数曲线

```mermaid
xychart-beta
    title "wkylin/pro-react-admin 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-23"]
    y-axis "stars" 946 --> 950
    line [947, 949, 949]
```

2026-11-24 947 → 2026-12-23 949（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 low · 依据 README sha `5427438d2d4e` · [字段定义](../../DATASET.md)*
