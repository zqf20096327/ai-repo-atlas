# wkylin/pro-react-admin

⭐ 949 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/wkylin/pro-react-admin) · [官网](https://pro-react-admin.vercel.app/) · 个人维护 · 中文 README

**企业 React 后台底座：多团队装配 + 租户权限审计**

同一份源码可切换 Vite 8 或 Webpack 5 构建的企业中后台底座，通过 project-registry 与模块契约 v2 装配入口、路由与资源，支持 Module Federation 多团队独立发布再由门户组装。内置租户隔离会话、双人审批的权限变更、写入与审计同事务的 API（SQLite 或 Vercel API + Neon PostgreSQL）。含 19 项质量门禁、108 个根脚本、185 个测试文件；技术底座助手页面需将模型密钥置于 API 进程。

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

- BUILD_TOOL=webpack 一键在 Vite 8 / Webpack 5 间切换
- 模块契约 v2 + route-policy 管理路由、资源与权限装配
- 租户会话绑定、权限变更双人审批、写入与审计同事务
- pnpm run project:create 从空白工程复用登录、组织与审计

## 适用场景

- 多团队各自发布子应用、门户统一组装的中后台
- 需要租户隔离与服务端授权的企业控制面
- 基于 preset enterprise 快速生成新业务工程

## 场景标签

 · 领域:Web 开发/企业前端工程

## 证据(README 行号)

> L5: **可插拔的企业 React 后台底座。** 同一份源码可选 Vite 或 Webpack；业务按模块契约装配；企业数据由独立 API 做租户隔离、服务端授权和事务审计。
> L35: 技术底座助手在 `admin` 真实模式和 `showcase` 中都有页面。模型密钥只放在 API 进程，不进入 `REACT_APP_*`。

## 星数曲线

```mermaid
xychart-beta
    title "wkylin/pro-react-admin 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 948 --> 950
    line [949, 949]
```

2026-11-27 949 → 2026-12-26 949（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `079e87488554` · [字段定义](../../DATASET.md)*
