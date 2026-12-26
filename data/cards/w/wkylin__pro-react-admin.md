# wkylin/pro-react-admin

⭐ 949 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/wkylin/pro-react-admin) · [官网](https://pro-react-admin.vercel.app/) · 个人维护 · 中文 README

**企业 React 后台底座：模块契约装配与租户权限审计**

基于 React 19 与 Ant Design 6 的可插拔企业前端底座，同一份源码经 BUILD_TOOL 切换 Vite 或 Webpack 5。通过 project-registry.json、模块契约 v2 与 route-policy 装配业务模块，含 21 个 workspace 项目。企业数据由独立 admin-api 做租户隔离、服务端授权与同事务审计，支持 SQLite 或 Vercel API + Neon PostgreSQL。内置技术底座助手页面，模型密钥仅存于 API 进程。提供 showcase 演示、admin 控制面、Module Federation 多团队装配与脚手架生成命令。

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

- 同一源码支持 Vite 8 / Webpack 5（BUILD_TOOL 切换）
- 模块契约 v2 + route-policy 管理路由、资源与权限装配
- 租户隔离、双人审批权限变更与同事务审计
- 支持 Module Federation 多团队独立发布与门户组装

## 适用场景

- 从企业底座快速生成自己的管理后台工程
- 多团队独立发布模块再由门户组装
- 需要租户隔离与审计的企业控制面系统

## 场景标签

 · 领域:前端开发/企业应用

## 证据(README 行号)

> L5: **可插拔的企业 React 后台底座。** 同一份源码可选 Vite 或 Webpack；业务按模块契约装配；企业数据由独立 API 做租户隔离、服务端授权和事务审计。
> L18: |装配|`config/project-registry.json` 管入口和产物。模块契约 v2 管路由、资源和 Provider。`route-policy` 管标题、菜单和权限。|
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cde81f9b2852` · [字段定义](../../DATASET.md)*
