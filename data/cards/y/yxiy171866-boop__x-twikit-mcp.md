# yxiy171866-boop/x-twikit-mcp

⭐ 41 · Python · MIT · 推送 2026-11-13 · [GitHub](https://github.com/yxiy171866-boop/x-twikit-mcp) · 个人维护 · 中文 README

**为 AI 助手提供 X (Twitter) 全流程操作工具的 MCP 服务端**

基于 twikit 库实现的 Model Context Protocol (MCP) 服务端，为 AI 助手、大语言模型及 AI Agent 提供 29 个与 X 平台交互的工具，覆盖发推（含图片）、评论读写、私信收发、用户资料与粉丝关系读取、趋势发现、推文搜索、点赞转推及优先账号动态聚合等操作。认证采用普通账号浏览器 Cookie（auth_token 与 ct0），无需官方 API；所有工具输出结构化 JSON，便于模型做条件判断与工具链编排。需 Python 3.10+，通过 Claude Desktop、Cursor 等客户端的 MCP 配置接入。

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

- 29 个 MCP 工具覆盖推文、评论、私信、用户资料、趋势等模块
- 使用浏览器 Cookie 认证，不经官方付费 API
- 统一 JSON 响应结构，明确区分成功与失败状态
- 内置运行时热补丁绕过上游 twikit 已知异常

## 适用场景

- 让 Claude Desktop 或 Cursor 中的 AI 助手代为发推、回复评论、收发私信
- 通过 AI 搜索与抓取推文、用户主页和互动数据
- 设置优先关注账号名单并聚合抓取其最新动态

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9: 本项目是基于 twikit 实现的 Model Context Protocol (MCP) 服务，专门为 AI 助手、大语言模型及各类 AI Agent 提供与 X (Twitter) 交互的能力。通过本服务，AI 能够自主调用工
> L15: 服务目前为 AI 助手提供以下 29 个 MCP 工具，按模块划分如下：
> L153: ### Claude Desktop

## 星数曲线

```mermaid
xychart-beta
    title "yxiy171866-boop/x-twikit-mcp 星数(近 12 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06"]
    y-axis "stars" 24 --> 42
    line [25, 30, 31, 34, 35, 36, 37, 38, 39, 40, 41, 41]
```

2026-11-01 25 → 2026-12-06 41（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9df1280cc02e` · [字段定义](../../DATASET.md)*
