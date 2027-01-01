# kabishou11/xhsctl

⭐ 15 · Rust · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/kabishou11/xhsctl) · 个人维护 · 中文 README

**给开发者与 AI Agent 提供的小红书纯 Rust CLI 与 MCP Server**

以单个约 16MB 的 Rust 二进制提供小红书 CLI 与 MCP 服务（stdio 与 Streamable HTTP），零 Python/Node/浏览器依赖，内嵌 QuickJS 与 Chrome TLS 指纹实现协议签名。提供 49 个只读 MCP 工具、4 Prompts、10 Resources 与 8 个 Skills，写操作仅经 dry-run→确认→审计流程，内置跨进程限流、日预算与 461/471 风控停机处置。本地 SQLite 沉淀追踪、选题、对标与发布历史，可导出 HTML/XLSX/Markdown。README 声明基于非官方接口，仅供学习与非商用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制实现 CLI、stdio MCP 与 Streamable HTTP MCP 三种入口
- 49 个只读 MCP 工具，写操作刻意不在 MCP 暴露，带 limit/fields/summary 上下文控制
- 直连创作者中心官方指标，SQLite 本地运营闭环与 HTML/XLSX 导出
- 内置限流/日预算/461 人工扫码验证/写操作审计等合规护栏

## 适用场景

- 让 Claude Code/Cursor 等 Agent 通过 MCP 读取小红书搜索与笔记数据
- 创作者本地追踪笔记曝光、CTR 与观众画像并生成复盘报告
- 采集与整理小红书调研素材并导出表格

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L30:  同时提供 CLI、stdio MCP 与 Streamable HTTP MCP。49 个只读工具 + 4 Prompts + 10 Resources + 8 模块化 Skills，支持 <code>limit</code> 
> L66: `xhsctl` 同时提供 **stdio MCP** 与 **Streamable HTTP MCP**，运行 `xhsctl mcp install --client auto` 即可自动检测并备份写入本地配置：
> L141: - **49 个只读 MCP 工具**：写操作（点赞、评论、关注、私信发送、发布提交、蒲公英邀请）**刻意不在 MCP 暴露**，彻底隔离 Agent 误写风险。

## 星数曲线

```mermaid
xychart-beta
    title "kabishou11/xhsctl 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-30 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `575ebd14d7b0` · [字段定义](../../DATASET.md)*
