# MrMebelMan/bambuddy-mcp

⭐ 14 · Python · GPL-3.0 · 推送 2026-10-22 · [GitHub](https://github.com/MrMebelMan/bambuddy-mcp) · 个人维护

**将 Bambuddy API 暴露给 AI 助手的 MCP 服务器**

基于 MCP 协议的服务器，启动时从运行中的 Bambuddy 实例获取 OpenAPI 规范，解析并索引 430+ 个 API 端点，动态生成工具供 AI 助手调用。默认只注册 list_categories、search_tools、execute_tool 等 3 个元工具以保持上下文窗口较小，AI 按需搜索、检查输入模式并执行；也可通过 BAMBUDDY_DIRECT_MODE 直接暴露全部工具。支持返回 JSON 文本或以 MCP ImageContent 形式返回相机快照等二进制内容，并提供 access_code、序列号、模型文件名的脱敏选项。需要 Python 3.10+、uv 与运行中的 Bambuddy 实例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 OpenAPI 规范动态生成 430+ 个 API 端点工具
- 默认 3 个元工具按需发现与调用，控制上下文占用
- 二进制响应（如相机快照）以 base64 ImageContent 返回
- access_code/序列号/模型文件名的响应脱敏配置

## 适用场景

- 通过对话查询打印机连接状态与打印进度
- 让 AI 助手向打印队列添加模型、查看耗材
- 在 AI 助手中查看打印机相机快照

## 场景标签

 · 领域:物联网/3D打印管理

## 证据(README 行号)

> L3: An MCP server that exposes the full Bambuddy REST API as tools for AI assistants.
> L5: This MCP server dynamically generates tools from Bambuddy's OpenAPI spec at startup, giving your AI assistant access
> L11: By default, only **3 meta-tools** are registered with the AI assistant:

## 星数曲线

```mermaid
xychart-beta
    title "MrMebelMan/bambuddy-mcp 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-22", "2026-12-26"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 13, 14, 14]
```

2026-12-04 10 → 2026-12-26 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `fc3324d0cb62` · [字段定义](../../DATASET.md)*
