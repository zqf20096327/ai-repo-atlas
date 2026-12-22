# runapi-ai/mcp

⭐ 58 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/runapi-ai/mcp) · [官网](https://runapi.ai) · 组织维护

**让 MCP 编码工具接入 RunAPI 目录、定价与媒体任务创建的 server**

RunAPI MCP Server 将 MCP 兼容的编码工具连接到 RunAPI：助手可浏览 160+ 模型目录（图像/视频/音频/utility 四类模态）、读取模型输入约束与运行时定价、检索提示词示例、创建媒体任务、轮询任务状态并查询账户余额。目录发现类工具基于内嵌构建期目录，无需 API key；任务创建等认证操作需浏览器登录、runapi login 或 RUNAPI_API_KEY。提供本地 stdio 包与托管远程端点两种接入方式，含幂等键防重复创建机制。纯客户端，不运行本地生成后端。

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

- 160+ 可执行模型，覆盖图像、视频、音频/音乐、utility 四类模态
- 目录/定价/提示词搜索工具无需 API key，基于内嵌构建期目录
- create_task 要求调用方生成幂等键，支持等待（SSE 最长 300 秒）或立即返回两种模式
- 支持 Claude Code、Cursor、VS Code、Windsurf、Roo Code 等 MCP 宿主及远程托管端点

## 适用场景

- 在编码助手内查询当前可用媒体模型与实时定价
- 通过自然语言让助手生成图像/视频/音乐任务
- 无头或 CI 环境用 RUNAPI_API_KEY 配置认证操作
- 检索可复用提示词模板并直接下发为媒体任务

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L20: RunAPI MCP Server connects MCP-compatible coding tools to RunAPI.
> L26: This package is a pure client.
> L3:  AI image generation, video generation, music creation, text-to-speech, prompt search, and model discovery — 160+ ex

## 星数曲线

```mermaid
xychart-beta
    title "runapi-ai/mcp 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-22"]
    y-axis "stars" 55 --> 59
    line [56, 58, 58]
```

2026-11-23 56 → 2026-12-22 58（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1f274aedc402` · [字段定义](../../DATASET.md)*
