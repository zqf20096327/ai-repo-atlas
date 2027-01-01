# linaproai/official-plugins

⭐ 10 · Go · Apache-2.0 · 推送 2026-09-04 · [GitHub](https://github.com/linaproai/official-plugins) · [官网](https://linapro.ai) · 组织维护 · 中文 README

**LinaPro 全栈框架的官方插件工作区**

LinaPro 官方第一方插件仓库，作为 Git 子模块挂载到主仓库的 apps/lina-plugins。包含 24 个插件：租户、组织、公告、监控、外登录/OIDC/LDAP、多云对象存储后端（腾讯 COS/阿里 OSS/华为 OBS/七牛/AWS S3/Azure）等，以及一个 WASM 动态插件示例。插件以源码编译进宿主或以 WASM 运行时分发两种模式交付，通过 plugin.yaml 清单声明菜单、依赖与分发治理，linactl 在构建时自动聚合源码插件。README 面向 LinaPro 插件开发者，规定目录契约、构建、路由与测试规范。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个官方插件：租户/组织/监控/外部登录/多云存储等
- 支持源码编译与 WASM 动态插件两种交付模式
- plugin.yaml 清单治理菜单、依赖、i18n 与分发策略
- linactl 自动聚合源码插件并生成 Go workspace

## 适用场景

- 为 LinaPro 框架开发或安装业务模块插件
- 接入 Google/Discord/企业 OIDC/LDAP 登录
- 为 LinaPro 配置多云对象存储后端
- 参考 WASM 示例开发运行时动态插件

## 场景标签

 · 领域:软件开发/框架生态

## 证据(README 行号)

> L3: `apps/lina-plugins/` is the first-party plugin workspace for LinaPro.
> L5: LinaPro positions `apps/lina-core` as the stable full-stack framework host. The host keeps universal framework capab

## 星数曲线

```mermaid
xychart-beta
    title "linaproai/official-plugins 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `4cbeb7987aac` · [字段定义](../../DATASET.md)*
