# wkylin/pro-react-admin

⭐ 949 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/wkylin/pro-react-admin) · [官网](https://pro-react-admin.vercel.app/) · 个人维护 · 中文 README

**给前端团队的可插拔企业 React 后台底座**

一个企业级 React 后台工程模板：同一份源码通过 BUILD_TOOL 切换 Vite 8 或 Webpack 5，以模块契约 v2、project-registry 和 route-policy 组织入口、路由与权限；内置租户会话隔离、双人审批、同事务审计、微前端 Module Federation 与 Storybook。技术栈为 React 19、Ant Design 6、TypeScript，要求 Node.js 与 pnpm；提供 showcase/admin/shell 等多个入口与脚手架命令。内置技术底座助手页面，模型密钥仅放 API 进程；SQLite 仅限单实例，多实例需 PostgreSQL。MIT 许可。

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

- 同一份源码经 BUILD_TOOL 切换 Vite 8 / Webpack 5
- 模块契约 v2 与 project-registry 管理入口、路由和 Provider
- 租户会话隔离、双人审批权限变更、写入与审计同事务
- Module Federation 微前端 Shell 按需加载子应用

## 适用场景

- 企业后台系统统一前端底座与权限审计
- 多团队独立发布、门户组装的微前端工程
- 从预设模板生成新业务工程起步

## 场景标签

 · 领域:前端工程化/企业应用

## 证据(README 行号)

> L5: **可插拔的企业 React 后台底座。** 同一份源码可选 Vite 或 Webpack；业务按模块契约装配；企业数据由独立 API 做租户隔离、服务端授权和事务审计。
> L52: 技术底座助手在 `admin` 真实模式和 `showcase` 中都有页面。模型密钥只放在 API 进程，不进入 `REACT_APP_*`。
> L36: |交付|21 个 workspace 项目。应用默认 Vite 8，`BUILD_TOOL=webpack` 切到 Webpack 5。`ci:quality` 串联 19 项检查，含导入边界、路由契约和助手知识包。|

## 星数曲线

```mermaid
xychart-beta
    title "wkylin/pro-react-admin 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 948 --> 950
    line [949, 949]
```

2026-12-02 949 → 2026-12-31 949（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7bcab3aec82c` · [字段定义](../../DATASET.md)*
