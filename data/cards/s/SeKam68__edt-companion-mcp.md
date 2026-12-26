# SeKam68/edt-companion-mcp

⭐ 10 · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/SeKam68/edt-companion-mcp) · [官网](https://sekam68.github.io/edt-companion-mcp/) · 个人维护

**1C:EDT 内置 MCP 服务器，让 AI 代理读取和编辑 EDT 项目**

以 OSGi 插件形式运行在 1C:EDT 内部，在本地 127.0.0.1:6868 起 HTTP MCP 服务器（JSON-RPC 2.0），向 Claude Code、Cursor、Cline 等 MCP 客户端暴露 50 个工具。覆盖元数据与 BSL 读取（含未保存的编辑器改动）、普通表单容器提取、元数据编辑（事务化操作包）、引用分析、验证标记、项目构建、yaxunit 测试运行与断点调试。仅作用于当前打开的 workspace，不启动独立 EDT 进程；可选 PII 输出过滤器（152-ФЗ 规则，默认关闭）。要求 EDT 2026.2+，2025.2/2026.1 支持已停止。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50 个工具经 HTTP MCP（JSON-RPC 2.0）暴露给任意 MCP 客户端
- 经 BM 事务读取未保存的编辑器改动，而非仅磁盘内容
- edit_metadata 单工具事务化编辑元数据，任一操作失败不留痕
- 内置普通表单 Form.oform 容器的读取/写入与可选 PII 脱敏过滤器

## 适用场景

- 让 AI 代理在 EDT 中读取配置元数据与 BSL 代码并生成修改
- 通过代理运行和调试 yaxunit 测试（断点、变量、单步执行）
- 向云端模型发送内容前过滤个人信息（PII）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: HTTP MCP-сервер внутри 1C:EDT. OSGi-плагин поднимает локальный сервер на
> L4: `http://127.0.0.1:6868/mcp` (JSON-RPC 2.0 + MCP) и отдаёт **50 инструментов**,
> L5: через которые AI-агент (Claude Code, Cursor, Cline, любой MCP-клиент) видит то

## 星数曲线

```mermaid
xychart-beta
    title "SeKam68/edt-companion-mcp 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-25 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `789165feb059` · [字段定义](../../DATASET.md)*
