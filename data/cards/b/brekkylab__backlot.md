# brekkylab/backlot

⭐ 238 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/brekkylab/backlot) · [官网](https://pypi.org/project/backlot) · 组织维护

**在本地模拟企业 SaaS API，供开发者无账号测试集成**

Backlot 以本地服务形式模拟 Slack、Gmail、Google Drive、Teams、GitHub、Jira、Notion、S3 等企业 API，复现官方响应结构、分页、认证、错误体与文档级 ACL，数据来自用户提供的确定性语料（SQLite 存储，可由 JSONL 导入）。开发者只需改一个 base URL 即可指向官方 SDK 测试，无需厂商账号、OAuth 审批、CI 密钥与外网。提供 `backlot import`/`serve` 命令、write-overlay 写入与重置端点，以及供 coding agent 使用的插件市场与 MCP 服务。仅模拟各 API 的文档化子集，非全部端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单进程/单端口模拟 12 个企业 SaaS API，路径前缀与官方 SDK 期望一致
- 语料驱动：JSONL 导入、确定性 id/token/ACL，本地与 CI 结果一致
- write-overlay 支持部分厂商写 API，供 agent 行为评分后重置语料
- 以 `backlot mcp` 将数据源作为 MCP 工具暴露，并自带 agent 插件市场

## 适用场景

- 构建或升级集成时，在无厂商账号的环境下获得真实分页与错误体
- 在 CI 中用同一语料做确定性集成测试并断言跨用户 ACL
- 用固定语料评估 RAG 检索或 agent 的读写行为
- 复现他人工作区数据触发的解析 bug 并保留失败测试

## 场景标签

 · 领域:开发工具/API 测试

## 证据(README 行号)

> L14: Backlot is a local emulator for Slack, Gmail, Google Drive, Microsoft Teams, GitHub, Jira, Notion, S3 and other ent
> L107: - 🤖 **Evaluating a RAG pipeline or an agent**. The same corpus, the same ids and the same answers on every run, so

## 星数曲线

```mermaid
xychart-beta
    title "brekkylab/backlot 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 224 --> 240
    line [227, 228, 227, 226, 225, 226, 225, 226, 229, 231, 232, 234, 235, 236, 235, 236, 239, 238, 238]
```

2026-11-25 227 → 2027-01-02 238（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7efbfde7efb2` · [字段定义](../../DATASET.md)*
