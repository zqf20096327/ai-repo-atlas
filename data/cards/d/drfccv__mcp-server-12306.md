# drfccv/mcp-server-12306

⭐ 432 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/drfccv/mcp-server-12306) · 个人维护 · 中文 README

**基于 MCP 的 12306 火车票查询服务，供 AI 客户端调用**

以 MCP Server 形式封装 12306 官方公开接口，提供余票、票价、车站搜索、经停站、中转换乘、时间工具共 7 个工具，支持 Stdio 与 Streamable HTTP 双传输模式，同一核心实例共享工具注册与分发。面向使用 Claude Desktop、Cursor 等 MCP 客户端的用户及自动化脚本开发者；网络请求带自动重试，配置通过环境变量或 .env 文件。README 注明仅供学习研究，禁止商业用途，无模型训练或推理功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个 MCP 工具：余票/票价/车站/换乘/经停/车次映射/时间
- Stdio 与 Streamable HTTP 双传输，stdio 与 HTTP 复用同一实例
- 全国 3400+ 车站支持中文/拼音/简拼/三字码模糊搜索
- 内置 /health、/schema/tools 等 HTTP 端点

## 适用场景

- 在 Claude Desktop 或 Cursor 中直接查询火车余票和换乘方案
- 自动化脚本批量抓取票价与经停站数据
- 本地或远程部署 MCP 服务供智能终端调用

## 场景标签

 · 领域:出行数据服务/LLM 工具集成

## 证据(README 行号)

> L3: **基于 Model Context Protocol (MCP) 的 12306 火车票查询服务**
> L14: 支持 **余票 / 票价 / 车站 / 经停 / 换乘 / 时间** 六大查询能力，开箱即用，适配 AI 助手、自动化脚本、智能终端等场景。
> L30: |🔌 **双传输模式**|Stdio（本地）\|Streamable HTTP（远程），同一核心实例共享|

## 星数曲线

```mermaid
xychart-beta
    title "drfccv/mcp-server-12306 星数(近 9 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-18", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 422 --> 434
    line [423, 425, 426, 428, 429, 430, 432, 433, 432]
```

2026-11-14 423 → 2026-12-13 432（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `b28cb4343c55` · [字段定义](../../DATASET.md)*
