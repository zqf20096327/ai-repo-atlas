# wkylin/pro-react-admin

⭐ 949 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/wkylin/pro-react-admin) · [官网](https://pro-react-admin.vercel.app/) · 个人维护 · 中文 README

**可插拔的企业 React 后台底座，含租户权限与审计**

面向企业前端团队的单仓库底座：同一份源码支持 Vite 8 / Webpack 5 双构建，通过模块契约 v2、project-registry 和 route-policy 装配业务模块，支持 Module Federation 微前端门户组装。提供租户会话绑定、双人审批的权限变更、同事务写入与审计、SCIM/OIDC 接口位。数据侧支持本地 SQLite 演示或 Vercel API + Neon PostgreSQL。内置技术底座助手页面，模型密钥只放在 API 进程。要求 Node.js >=22.22.2 与 pnpm >=11，MIT 许可。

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

- 同一份源码经 BUILD_TOOL 切换 Vite 8 / Webpack 5 构建
- 21 个 workspace 项目与 Module Federation 微前端门户
- 租户会话绑定、双人审批权限变更与同事务审计
- pnpm run project:create 从预设生成企业入口

## 适用场景

- 为企业后台项目搭建带权限与审计的起步底座
- 多团队独立发布模块、由门户 Shell 组装
- 生成中英双语的企业级管理界面工程

## 场景标签

 · 领域:前端工程/企业应用

## 证据(README 行号)

> L5: **可插拔的企业 React 后台底座。** 同一份源码可选 Vite 或 Webpack；业务按模块契约装配；企业数据由独立 API 做租户隔离、服务端授权和事务审计。
> L36: |交付|21 个 workspace 项目。应用默认 Vite 8，`BUILD_TOOL=webpack` 切到 Webpack 5。`ci:quality` 串联 19 项检查，含导入边界、路由契约和助手知识包。|
> L52: 技术底座助手在 `admin` 真实模式和 `showcase` 中都有页面。模型密钥只放在 API 进程，不进入 `REACT_APP_*`。

## 星数曲线

```mermaid
xychart-beta
    title "wkylin/pro-react-admin 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 948 --> 950
    line [949, 949]
```

2026-11-28 949 → 2026-12-27 949（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2a0102c1ec4f` · [字段定义](../../DATASET.md)*
