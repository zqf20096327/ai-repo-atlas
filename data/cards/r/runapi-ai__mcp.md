# runapi-ai/mcp

⭐ 58 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/runapi-ai/mcp) · [官网](https://runapi.ai) · 组织维护

**把 160+ 生成式模型接入 MCP 编码工具的 RunAPI 服务器**

RunAPI MCP Server 让 MCP 兼容的编码助手浏览 RunAPI 模型目录、查询运行时定价、搜索提示模板、创建媒体任务、轮询任务状态并检查账户余额；目录工具使用构建期内嵌目录，无需 API key 即可使用，任务创建与余额查询需登录或设置 RUNAPI_API_KEY。提供本地 stdio 与托管 MCP 两种接入方式，纯客户端，不在本地运行生成后端。支持 Claude Code 一键注册命令及 Cursor/VS Code/Windsurf/Roo Code 的配置生成回退命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个业务工具：模型目录、定价、提示搜索、任务创建/状态、余额
- 托管 MCP 端点 https://mcp.runapi.ai/mcp，无需本地 Node.js
- create_task 要求调用方生成幂等键，含等待与异步两种模式
- 目录与提示搜索在登录前可用（匿名限额 20 次/天）

## 适用场景

- 在编码助手中用自然语言查找可用的图像/视频/音频模型与当前价格
- 让助手代为提交并跟踪媒体生成任务
- 搜索带示例图与可直接调用请求体的提示模板
- 团队通过 .mcp.json 共享同一 MCP 服务器配置

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L20: RunAPI MCP Server connects MCP-compatible coding tools to RunAPI.
> L26: This package is a pure client.
> L43: For Local MCP over stdio, install RunAPI with Claude Code's MCP command:

## 星数曲线

```mermaid
xychart-beta
    title "runapi-ai/mcp 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-26", "2026-12-08"]
    y-axis "stars" 55 --> 59
    line [56, 58, 58]
```

2026-11-08 56 → 2026-12-08 58（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `60c249b420fd` · [字段定义](../../DATASET.md)*
