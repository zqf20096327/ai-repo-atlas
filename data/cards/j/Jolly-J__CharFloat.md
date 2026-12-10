# Jolly-J/CharFloat

⭐ 10 · TypeScript · MIT · 推送 2026-10-27 · [GitHub](https://github.com/Jolly-J/CharFloat) · [官网](https://charfloat.online/) · 个人维护 · 中文 README

**MCP 桥接工具：让 AI 客户端直接就地操作本地 WPS/Office 文档**

字浮 CharFloat 是一个本地运行的 MCP Server，通过 stdio/SSE 接收 AI 客户端的工具请求，经快照层与适配层转化为 WPS 或 Office 的本地 API 调用，实现对当前打开文档的就地增量读写，保留原有公式、格式与排版。写入前自动保存快照，支持一键撤回。提供桌面客户端（自动安装 WPS/Office 插件）与源码构建（npm）两种方式，实测覆盖 Windows/macOS 的 WPS 与 Microsoft Office。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过标准 MCP 协议（stdio/SSE）供 AI 客户端挂载调用
- 就地修改当前打开的工作簿，继承原有公式、格式与排版
- 每次写入前本地快照，支持秒级撤回
- 本地回环通道闭环，无外部服务器中转

## 适用场景

- 让 Claude、Cursor 等客户端直接补数、算同比而不破坏原公式
- 按口语化规则对表格行做条件标色
- 就地生成原生图表并摆放到指定位置
- AI 改坏文件后用快照一键还原

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L33: **字浮 CharFloat** 就是我为了解决这个痛点自己搓出来的“外挂双手”：纯本地运行、不传云端，通过标准 MCP 协议，让 AI 直连你桌面上正在跑的 WPS / Office，读懂当前活体文档，**指哪改哪，改动当场呈现
> L72: 1. **协议层**：AI 客户端通过本地 stdio 或 SSE 向字浮发送标准 MCP 工具请求；
> L54: 通过标准的 MCP 协议接入，主流支持 MCP 的 AI 工具基本都能直接挂载：

## 星数曲线

```mermaid
xychart-beta
    title "Jolly-J/CharFloat 星数(近 4 点)"
    x-axis ["2026-10-18", "2026-10-22", "2026-12-09", "2026-12-10"]
    y-axis "stars" 6 --> 11
    line [7, 8, 10, 10]
```

2026-10-18 7 → 2026-12-10 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2913c59ff480` · [字段定义](../../DATASET.md)*
