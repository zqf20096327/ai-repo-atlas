# TencentCloudBase/CloudBase-AI-Toolkit

⭐ 1,177 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/TencentCloudBase/CloudBase-AI-Toolkit) · [官网](https://docs.cloudbase.net/ai/cloudbase-ai-toolkit/) · 组织维护 · 中文 README

**让 AI 编码工具通过 MCP/Skills 操作 CloudBase 后端并部署**

腾讯云 CloudBase 的 AI 集成层：通过 Plugin（一键安装 MCP Server、Agent Skills 与 Hooks）、场景化 Skills（Web/小程序/数据库/鉴权/云函数）与 MCP（登录、查询与修改数据、管理函数与托管、读日志、部署）三部分，把 CloudBase 的数据库、存储、鉴权、云函数、Cloud Run 后端能力接入 AI IDE。需要用户自备 CloudBase 环境与 Node.js v18.15.0+；支持远程 OAuth 与静态密钥两种 MCP 连接方式，远程模式不具备本地文件上传等特性。面向使用 Cursor、Claude Code 等 AI 编码工具的开发者。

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

- MCP Server 支持登录、数据库 CRUD、云函数/Cloud Run 部署调试、托管发布与日志查看
- Plugin 一次安装 MCP Server、Agent Skills 与 Hooks，减少逐 IDE 配置
- 支持远程 OAuth（浏览器授权、密钥不入配置文件）、静态密钥（CI/CD）与本地 npx 三种连接模式
- 覆盖 25+ AI IDE/CLI 的接入指南（Claude Code、Cursor、Gemini CLI、Kimi 等）

## 适用场景

- 在对话中让 AI 直接建库、写权限规则并部署云函数
- 用 Skills 让 AI 按照可用的小程序/数据库实践生成代码
- CI/自动化场景用远程 MCP 加静态密钥做部署

## 场景标签

 · 领域:开发者工具/云服务集成

## 证据(README 行号)

> L7: The CloudBase integration layer for AI coding tools: Plugin installs the stack, Skills steer how code is written, MC
> L43: CloudBase is Tencent Cloud’s AI-native all-in-one backend (database, storage, auth, cloud functions, Cloud Run, and
> L51: This repository ships the npm package `@cloudbase/cloudbase-mcp`, Skills, and AI plugins.

## 星数曲线

```mermaid
xychart-beta
    title "TencentCloudBase/CloudBase-AI-Toolkit 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1146 --> 1179
    line [1148, 1162, 1163, 1164, 1165, 1167, 1168, 1169, 1167, 1170, 1169, 1170, 1171, 1174, 1176, 1177, 1177]
```

2026-11-07 1,148 → 2026-12-07 1,177（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `16deab9620a9` · [字段定义](../../DATASET.md)*
