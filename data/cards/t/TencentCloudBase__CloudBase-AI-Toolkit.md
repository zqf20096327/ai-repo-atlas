# TencentCloudBase/CloudBase-AI-Toolkit

⭐ 1,186 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/TencentCloudBase/CloudBase-AI-Toolkit) · [官网](https://docs.cloudbase.net/ai/cloudbase-ai-toolkit/) · 组织维护 · 中文 README

**让 AI 编码工具在对话中操作 CloudBase 后端的 MCP/插件工具集**

面向 Cursor、Claude Code 等 AI IDE 的腾讯云 CloudBase 接入层，由三部分组成：Plugin 一键安装 MCP Server、Skills 与 Hooks；Agent Skills 提供小程序/数据库/登录/云函数等场景约束；MCP 支持在对话中登录、读写数据、管理函数与托管部署。提供远程 HTTP、OAuth、静态密钥、本地 npx 四种连接方式，需自备 CloudBase 环境与 Node.js 18.15+。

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

- MCP Server 支持数据库 CRUD、云函数部署调试、静态托管与小程序发布
- 提供远程 HTTP、OAuth、静态密钥、本地 npx 四种连接模式
- Plugin 一次安装 MCP Server、Skills 与 Hooks，减少逐 IDE 配置
- v2.40 新增 auth_v4 用户管理与 Supabase 迁移到 CloudBase PostgreSQL 的 Skill

## 适用场景

- 用 AI IDE 开发 Web 或微信小程序时直接部署后端
- 在对话中管理数据库、权限规则与云函数
- CI/自动化场景通过静态密钥接入 MCP

## 场景标签

 · 领域:云计算/AI 开发工具链

## 证据(README 行号)

> L7: The CloudBase integration layer for AI coding tools: Plugin installs the stack, Skills steer how code is written, MC
> L43: CloudBase is Tencent Cloud’s AI-native all-in-one backend (database, storage, auth, cloud functions, Cloud Run, and
> L49: |**MCP**|Login, query and change data, manage functions and hosting, read logs—from the conversation|

## 星数曲线

```mermaid
xychart-beta
    title "TencentCloudBase/CloudBase-AI-Toolkit 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1170 --> 1187
    line [1171, 1174, 1176, 1177, 1176, 1177, 1178, 1179, 1180, 1181, 1182, 1183, 1186, 1186]
```

2026-12-02 1,171 → 2026-12-31 1,186（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `88db02916360` · [字段定义](../../DATASET.md)*
