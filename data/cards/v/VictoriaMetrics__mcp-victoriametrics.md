# VictoriaMetrics/mcp-victoriametrics

⭐ 253 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/VictoriaMetrics/mcp-victoriametrics) · [官网](https://victoriametrics.com/) · 组织维护

**为 MCP 客户端接入 VictoriaMetrics 实例的 MCP 服务器**

VictoriaMetrics 官方的 Model Context Protocol 服务器实现，让 MCP 客户端（如 Claude Desktop 等）调用 VictoriaMetrics 的只读 API：查询与绘图指标、导出序列、分析与测试告警/记录规则、探查基数与指标使用统计、调试 relabel/降采样/保留策略，并集成 VictoriaMetrics Cloud。内置可离线搜索的最新文档。支持 stdio/SSE/Streamable HTTP 三种传输模式，通过环境变量配置，提供二进制、Docker、源码构建与 Helm 多种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 暴露 VictoriaMetrics 几乎全部只读 API（VMUI 可用功能）
- 内嵌可离线搜索的 VictoriaMetrics 文档
- 支持 stdio、SSE、Streamable HTTP 三种传输模式
- 支持接入 VictoriaMetrics Cloud（VMC_API_KEY）

## 适用场景

- 在 MCP 客户端对话中查询和调试 VictoriaMetrics 指标
- 让 AI 助手分析告警/记录规则与 relabel 配置
- 探索指标基数与使用统计做监控排查
- 离线检索 VictoriaMetrics 文档辅助运维

## 场景标签

 · 领域:监控/可观测性

## 证据(README 行号)

> L10: The implementation of Model Context Protocol (MCP) server for VictoriaMetrics.
> L12: This provides access to your VictoriaMetrics instance and seamless integration with VictoriaMetrics APIs and docume
> L17: This MCP server allows you to use almost all read-only APIs of VictoriaMetrics, i.e. all functions available in VMU

## 星数曲线

```mermaid
xychart-beta
    title "VictoriaMetrics/mcp-victoriametrics 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-12-05", "2026-12-06", "2026-12-16", "2026-12-19", "2026-12-23"]
    y-axis "stars" 246 --> 254
    line [247, 249, 248, 250, 251, 252, 253, 253]
```

2026-11-24 247 → 2026-12-23 253（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f44a8bf26bc9` · [字段定义](../../DATASET.md)*
