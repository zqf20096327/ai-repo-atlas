# runapi-ai/mcp

⭐ 58 · TypeScript · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/runapi-ai/mcp) · [官网](https://runapi.ai) · 组织维护

**让 MCP 编码助手接入 RunAPI 媒体模型目录与任务创建的服务器**

RunAPI MCP Server 将 MCP 兼容编码工具连接到 RunAPI 平台，提供 8 个工具：浏览 160+ 模型目录（图像/视频/音频/utility 四类模态）、查询运行时价格、搜索提示示例、浏览器登录、创建媒体任务（要求调用方生成幂等键）、查询任务状态与账户余额。发现类工具免 API key，使用构建期内嵌目录；认证类操作需 RunAPI 登录或环境变量密钥。本体为纯客户端，不运行本地生成后端，另提供 https://mcp.runapi.ai/mcp 托管端点。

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

- 8 个 MCP 工具覆盖模型发现、价格查询、提示搜索、任务创建与余额检查
- 160+ 可执行模型覆盖图像、视频、音频与 utility 四种模态
- create_task 强制幂等键（1-512 字符），支持等待（SSE，最长 300 秒）与立即返回两种模式
- 托管 MCP 端点无需 Node.js 安装，支持 OAuth 或 bearer 密钥

## 适用场景

- 在编码助手内用自然语言查找可用的媒体生成模型及当前价格
- 通过对话式助手生成产品图、视频或音乐任务并跟踪完成状态
- 团队在仓库中共享同一份 .mcp.json MCP 服务器配置
- 无头/CI 环境用环境变量密钥调用任务与余额工具

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L20: RunAPI MCP Server connects MCP-compatible coding tools to RunAPI.
> L26: This package is a pure client.
> L97: The catalog, pricing, and prompt search tools are designed for funnel-top discovery inside coding tools.

## 星数曲线

```mermaid
xychart-beta
    title "runapi-ai/mcp 星数(近 3 点)"
    x-axis ["2026-10-30", "2026-11-26", "2026-12-02"]
    y-axis "stars" 55 --> 59
    line [56, 58, 58]
```

2026-10-30 56 → 2026-12-02 58（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `bdeecd9015c4` · [字段定义](../../DATASET.md)*
