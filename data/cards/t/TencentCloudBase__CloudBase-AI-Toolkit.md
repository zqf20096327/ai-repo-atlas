# TencentCloudBase/CloudBase-AI-Toolkit

⭐ 1,179 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/TencentCloudBase/CloudBase-AI-Toolkit) · [官网](https://docs.cloudbase.net/ai/cloudbase-ai-toolkit/) · 组织维护 · 中文 README

**把腾讯云 CloudBase 后端接入 AI 编程工具的 Toolkit**

面向 Cursor、Claude Code、CodeBuddy 等 AI IDE 的集成层：Plugin 一键安装 MCP Server、Agent Skills 与 Hooks；Skills 以场景化知识约束代码写法；MCP 让 AI 在对话中登录环境、查询与修改数据库、管理云函数与静态托管、查看日志并部署。要求用户自备 CloudBase 环境与支持 Plugin/MCP 的 AI 工具，Node.js 18.15+。支持远程 MCP（OAuth 或静态密钥）、本地 npx 运行与自托管 Cloud Mode，敏感操作需人工确认。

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

- Plugin + Agent Skills + MCP 三件套，覆盖数据库/函数/存储/认证/部署
- MCP 支持远程 HTTP（OAuth/静态密钥）、本地 npx、自托管 Cloud Mode 三种接入方式
- 支持 PostgreSQL 与文档数据库的 CRUD、权限与安全规则操作
- 覆盖 20+ 支持 Plugin/MCP 的 AI IDE 安装指南

## 适用场景

- 用 Cursor/Claude Code 等 AI IDE 直接建库、写云函数并部署到 CloudBase
- 开发微信小程序/Web 应用时让 AI 在对话中管理后端资源
- CI/自动化场景用静态密钥接入远程 MCP

## 场景标签

 · 领域:云开发/开发者工具

## 证据(README 行号)

> L7: The CloudBase integration layer for AI coding tools: Plugin installs the stack, Skills steer how code is written, MC
> L43: CloudBase is Tencent Cloud’s AI-native all-in-one backend (database, storage, auth, cloud functions, Cloud Run, and
> L51: This repository ships the npm package `@cloudbase/cloudbase-mcp`, Skills, and AI plugins.

## 星数曲线

```mermaid
xychart-beta
    title "TencentCloudBase/CloudBase-AI-Toolkit 星数(近 16 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16"]
    y-axis "stars" 1164 --> 1180
    line [1165, 1167, 1168, 1169, 1167, 1170, 1169, 1170, 1171, 1174, 1176, 1177, 1176, 1177, 1178, 1179]
```

2026-11-17 1,165 → 2026-12-16 1,179（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e6cca2145ac9` · [字段定义](../../DATASET.md)*
