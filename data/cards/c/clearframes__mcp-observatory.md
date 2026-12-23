# clearframes/mcp-observatory

⭐ 112 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/clearframes/mcp-observatory) · [官网](https://clearframecode.com/observatory/?utm_source=mcp-observatory&utm_medium=github&utm_campaign=opensource) · 组织维护 · 中文 README

**MCP 服务器安全测试工具：扫描、审计、对比与回放**

面向发布自定义 MCP 服务器的团队与维护者，提供本地安全测试：扫描连接、模拟攻击、检测 schema 漂移、录制/回放/验证会话、生成合规证据（receipt）与健康评分徽章；通过 setup-ci 生成 GitHub Action 与 SARIF 上报。无需账户，本地仪表盘浏览历史；可选接入 ClearFrame CLI/Mac 应用继续审查，另含 protect/enforce 的默认拒绝连接与运行时拦截代理。Node.js 20+ 运行。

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

- 一条命令 CI 接入（setup-ci）与 GitHub Code Scanning SARIF 输出
- 录制/回放/验证工作流用于回归测试与 schema 漂移检测
- 安全扫描覆盖 shell 注入面、文件系统越权、缺失认证等模式
- serve 模式使自身成为 MCP 服务器供 agent 调用

## 适用场景

- MCP 服务器上线前做安全扫描与攻击模拟
- 在 CI 中持续检测工具 schema 漂移与回归
- 为团队生成合规证据与安全评分徽章

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L30: **Free, open-source MCP security testing from ClearFrame.** MCP Observatory is the CI-native security tool for team
> L117: - **MCP server mode** so agents can inspect other MCP servers directly
> L207: |`serve`|Start as an MCP server for AI agents|

## 星数曲线

```mermaid
xychart-beta
    title "clearframes/mcp-observatory 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-20", "2026-12-23"]
    y-axis "stars" 111 --> 115
    line [114, 113, 114, 113, 112, 112]
```

2026-11-24 114 → 2026-12-23 112（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `6845f001362b` · [字段定义](../../DATASET.md)*
