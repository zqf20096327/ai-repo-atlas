# TencentCloudBase/CloudBase-AI-Toolkit

⭐ 1,179 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/TencentCloudBase/CloudBase-AI-Toolkit) · [官网](https://docs.cloudbase.net/ai/cloudbase-ai-toolkit/) · 组织维护 · 中文 README

**为 AI 编码工具接入腾讯云 CloudBase 后端的插件/MCP 工具包**

该仓库将腾讯云 CloudBase 后端（数据库、认证、云函数、存储、Cloud Run、静态托管）接到 AI 编码工具中，由三部分组成：Plugin 一次性安装 MCP Server、Agent Skills 与 Hooks；Skills 提供场景化的编码约束（Web/小程序/数据库/认证等）；MCP 让 AI 在对话中登录环境、查询修改数据、管理函数与托管并部署。需自备 CloudBase 环境与支持 MCP 的工具，本地模式要求 Node.js 18.15.0+；远程模式不支持本地文件功能，国际站点未提供 NoSQL 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Plugin/Skills/MCP 三件套：插件安装、技能约束、对话内操作后端
- MCP 提供远程 HTTP、OAuth、静态凭证与本地 npx 四种连接模式
- 支持数据库 CRUD、云函数部署调试、登录方式与存储、静态托管与小程序发布
- 覆盖 Claude Code、Cursor、CodeBuddy 等约 24 款 AI IDE/CLI 的接入指南

## 适用场景

- 让 Cursor/Claude Code 等 AI IDE 直接创建和操作 CloudBase 数据库与云函数
- 用对话方式开发带登录、数据库、权限的 Web 应用或微信小程序并部署
- 在 CI/自动化中以静态凭证连接 MCP 远程端点

## 场景标签

 · 领域:AI 开发工具/云服务集成

## 证据(README 行号)

> L7: The CloudBase integration layer for AI coding tools: Plugin installs the stack, Skills steer how code is written, MC
> L43: CloudBase is Tencent Cloud’s AI-native all-in-one backend (database, storage, auth, cloud functions, Cloud Run, and
> L49: |**MCP**|Login, query and change data, manage functions and hosting, read logs—from the conversation|

## 星数曲线

```mermaid
xychart-beta
    title "TencentCloudBase/CloudBase-AI-Toolkit 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18"]
    y-axis "stars" 1166 --> 1180
    line [1167, 1168, 1169, 1167, 1170, 1169, 1170, 1171, 1174, 1176, 1177, 1176, 1177, 1178, 1179, 1179]
```

2026-11-19 1,167 → 2026-12-18 1,179（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6cd4058f55ca` · [字段定义](../../DATASET.md)*
