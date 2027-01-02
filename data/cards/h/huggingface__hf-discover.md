# huggingface/hf-discover

⭐ 56 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/huggingface/hf-discover) · 组织维护

**给用户与其 Agent 搜索发现 ARD 兼容资源目录的客户端与服务器**

实现 ARD（Agentic Resource Discovery）v0.91 规范的客户端与服务器：CLI 提供 search/list/navigate/validate 等命令，可查询 Hugging Face 默认目录或任意 `--registry-url` 指定的 ARD 兼容注册表；服务器提供 `POST /search`、`GET /agents` 等端点，合并 Meilisearch 索引的 skills 与 Hugging Face Spaces 语义搜索，返回技能文件或 MCP Server Card 条目，并生成 SKILL.md 工件供客户端按常规流程加载。附 REST API 与 MCP 工具端点、HMAC 签名分页与一致性测试服务器。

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

- 符合 ARD v0.91 / AI Catalog v0.9 的 Client 与 Server 实现
- CLI 支持 search、list、navigate、validate、mcp-server-json、serve 等命令
- 合并 Meilisearch skills 索引与 Hugging Face Spaces 语义搜索
- HMAC 签名 pageToken 无状态分页与确定性排序

## 适用场景

- 让我的 Agent 语义搜索可用的 skills 与 MCP Server
- 从一个网站出发自动发现并遍历联邦注册的 AI 目录
- 校验某个域名或文件是否符合 ARD 清单规范

## 场景标签

`语义搜索` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: An Agent Resource Discovery (ARDs) compliant Client and Server.
> L5: The CLI can be used by you - or your agent - to search, discover and navigate any ARDs compliant registry.
> L17: The Server provides semantic search to thousands of Skills and MCP Servers to connect to your agent.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/hf-discover 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-31", "2027-01-02"]
    y-axis "stars" 49 --> 57
    line [50, 51, 52, 54, 56, 56]
```

2026-12-03 50 → 2027-01-02 56（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `72b043a0c34c` · [字段定义](../../DATASET.md)*
