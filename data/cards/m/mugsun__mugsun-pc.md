# mugsun/mugsun-pc

⭐ 4 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mugsun/mugsun-pc) · [官网](https://docs.mugsun.com/pc/) · 组织维护 · 中文 README

**Vue 3 企业级管理后台前端：RBAC、工作流、低代码、AI 与 GIS 模块**

基于 Vue 3.5 + TypeScript + Vite 7 + Element Plus 的管理后台前端，配套 mugsun-boot 后端使用。核心内置动态 RBAC（权限由后端下发）、多租户、工作流与低代码生成器；AI 智能中心（模型/知识库/编排画布/MCP/配额账单）、二三维 GIS、埋点与会话回放三个模块按需插拔，支持构建期开关裁剪与运行期能力探测。提供本地开发与 Docker 多架构镜像部署，内置国密 SM2/SM4 传输加密、严格 CSP、Playwright 测试与产物体积预算等工程守卫。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后端驱动动态权限：路由与按钮权限码由 /auth/info 下发，无前端硬编码权限树
- AI/GIS/埋点三模块按需插拔，支持构建期裁剪 + 运行期能力探测
- 国密 SM2/SM4 传输加密、严格 CSP 与零 eval CI 守卫
- 883 条 Vitest 测试 + 42 套 Playwright 自动化测试

## 适用场景

- 搭建多租户企业级管理后台并对接 mugsun-boot 后端
- 在管理系统中集成 AI 编排、知识库与对话助手模块
- 需要二维/三维 GIS 工作台的空间数据管理场景
- 通过低代码生成器与工作流加速业务应用搭建

## 场景标签

`工作流自动化` `代码生成` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L9:  Vue 3.5 + TypeScript + Vite 7 + Element Plus 企业级管理后台：后端驱动动态权限、按需插拔 AI / 二三维 GIS / 埋点与会话回放、国密 SM2/SM4 传输加密与严格 CSP 加固
> L116: |**AI 智能中心**（`modules/ai`）|按需插拔|多模型与密钥托管、知识库向量检索、应用编排画布、提示词、MCP 工具、数据集、用量配额账单与悬浮对话助手（文档）|

## 星数曲线

```mermaid
xychart-beta
    title "mugsun/mugsun-pc 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b6adbf93d47b` · [字段定义](../../DATASET.md)*
