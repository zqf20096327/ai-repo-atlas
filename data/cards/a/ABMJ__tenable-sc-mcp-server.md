# ABMJ/tenable-sc-mcp-server

⭐ 10 · Python · GPL-3.0 · 推送 2026-06-24 · [GitHub](https://github.com/ABMJ/tenable-sc-mcp-server) · [官网](https://github.com/ABMJ/tenable-sc-mcp-server) · 个人维护

**为 Tenable Security Center 提供 MCP 接口的服务器**

面向 MCP 客户端的 Tenable Security Center API 代理服务器，提供 6 个高层漏洞查询工具与统一 CRUD、目录浏览、分析查询等核心工具，覆盖 100+ REST 资源。通过 Redis 缓存与按数据类型区分的 TTL 降低 token 消耗并缩短响应时间，内置统一 filters 过滤系统（55+ 过滤器）与范围格式校验。部署支持 Docker Compose、独立 Docker 与本地 Python，需自行配置 Tenable.sc URL 与 API 密钥；非 Tenable 官方项目，无内置认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个高层工具针对 LLM 优化 token 消耗，统一 filters 参数支持 55+ 过滤器
- Redis 智能缓存，按数据类型设置 TTL（120-300s）
- 覆盖 Tenable.sc REST API 100+ 资源，强制继承原有 RBAC 权限
- 提供 Docker Compose 健康检查部署与缓存管理工具

## 适用场景

- 在 Claude Desktop / OpenCode 中通过自然语言查询漏洞与资产
- CVE 爆发时快速评估受影响 IP 与补丁缺口
- 让 LLM 代理执行 Tenable.sc 资源的增删改查与分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: Production-ready Model Context Protocol (MCP) server for Tenable Security Center Plus. Features intelligent caching
> L104: MCP Client (OpenCode/Claude)

## 星数曲线

```mermaid
xychart-beta
    title "ABMJ/tenable-sc-mcp-server 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-19 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3740daf072b6` · [字段定义](../../DATASET.md)*
