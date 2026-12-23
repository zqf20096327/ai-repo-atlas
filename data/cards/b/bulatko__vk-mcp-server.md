# bulatko/vk-mcp-server

⭐ 20 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/bulatko/vk-mcp-server) · [官网](https://www.npmjs.com/package/vk-mcp-server) · 个人维护

**让 Claude 等 AI 助手通过 MCP 接口操作 VK 社交网络的工具服务**

以 MCP 服务器形式提供 25 个工具，覆盖用户、墙、社区、照片、故事、社区消息、点赞与统计，支持以社区身份读写（发帖、评论、发布故事、回复消息）。关键机制包括：每个工具声明输出 schema、分页元信息、按 token 类型过滤可用工具、限流自动退避与错误信息带修复建议。写入操作带标注供客户端确认。提供 .mcpb 一键安装、VS Code 一键安装与 npm 运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 25 个工具覆盖 VK 用户/墙/社区/照片/故事/消息/点赞/统计
- 写入操作带 MCP 标注（readOnlyHint/destructiveHint），客户端可先询问再执行
- 服务器启动时探测 token 类型，只向模型展示其可及的工具
- --check 命令识别三种 token 类型并探测实际可达能力

## 适用场景

- 在 Claude Desktop 中直接查看 VK 墙、社区与个人主页卡片
- 让 AI 助手以社区身份起草并代发帖子、回复私信
- 生成社区摘要、互动报告等预置工作流（Prompts）

## 场景标签

 · 领域:社交网络/AI 工具接入

## 证据(README 行号)

> L10:  Model Context Protocol (MCP) server for VK (VKontakte) social network API
> L14:  Enables AI assistants like Claude to interact with VK through a standardized interface.
> L30: - **25 tools** across users, walls, communities, photos, stories, community

## 星数曲线

```mermaid
xychart-beta
    title "bulatko/vk-mcp-server 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-23"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-24 19 → 2026-12-23 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3e42ed263e47` · [字段定义](../../DATASET.md)*
