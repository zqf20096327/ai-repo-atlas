# ahyield/eze

⭐ 25 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ahyield/eze) · [官网](https://eze.page) · 个人维护

**给团队自托管私有网站：上传 HTML 文件夹即得带数据库与 AI 的内网站点**

面向单一组织内部的静态站点托管平台：用户上传 HTML 文件夹或 .zip，生成仅登录成员可访问的 `<site>.域名` 子域站点。每个站点内置数据库、实时更新、文件上传、多人房间与浏览器 SDK。部署即上传 tarball 并原子切换目录；单二进制加单 SQLite 文件即可运行；强制 OIDC/header/dev 三种认证之一，拒绝公网邮箱域名。AI 功能（eze.ai）作为可选能力，需管理员配置 API key 与每人每日 token 预算；提供 MCP 工具让编码代理读 SDK 文档并部署站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制 + 单 SQLite 文件，可在小型 VM 上运行
- 每站点内置数据库、实时更新、文件上传与身份 SDK
- eze mcp 提供 sdk_docs、deploy_folder 等 MCP 工具供编码代理调用
- AI 调用带每人每日 token 预算与并发上限，用量按人/站/日记录

## 适用场景

- 团队内部投票页、看板等小工具的快速部署
- 让 Claude Code 等编码代理通过 MCP 直接生成并部署内部站点
- 替代把内部页面随手放到公网的做法

## 场景标签

 · 领域:开发/部署工具

## 证据(README 行号)

> L6: No frameworks, pipelines or config files. Need data? Every site gets a database, realtime updates, file uploads,
> L107: |`EZE_AI_PROVIDER`|inferred|`anthropic` or `openai`. Only needed if both providers' settings are present. Without 
> L143: `eze mcp` gives an MCP client eze's tools, signed in as you through `eze login`. Ask your

## 星数曲线

```mermaid
xychart-beta
    title "ahyield/eze 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-20", "2026-12-21"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-22 24 → 2026-12-21 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `99a42cde2073` · [字段定义](../../DATASET.md)*
