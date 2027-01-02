# dkedar7/fast_dash

⭐ 130 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/dkedar7/fast_dash) · [官网](https://docs.fastdash.app) · 个人维护

**把 Python 函数一键变成 Web 应用的框架，可加聊天助手并开放给 AI agent**

基于 Plotly Dash 的 Python 库：用 @fastdash 装饰器检查函数签名，按类型提示与默认值自动生成输入/输出组件（数字、下拉、日期、图片、DataFrame 表格、Plotly 图等），并以少于五行代码启动 Web 服务。支持 chat=True 将回调变成流式聊天应用（不内置 LLM 提供商）、传入 agent 驱动应用输入输出、mcp_server=True 暴露 MCP 服务端供 Claude Code/Cursor 等 agent 检查与操作应用。另提供选项卡多函数、多步向导、级联下拉、ASCII 布局等模式，MIT 许可，文档在 docs.fastdash.app。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按类型提示自动映射 UI 组件（str/int/DataFrame/Plotly Figure 等）
- chat=True 生成流式聊天界面，不绑定任何 LLM 提供商
- mcp_server=True 在同一端口暴露 MCP 服务端，agent 可 inspect 与驱动应用
- 支持多函数选项卡应用与 steps= 多步向导

## 适用场景

- 把数据处理函数快速包装成可分享的网页工具
- 为已有函数式应用添加可配置模型的聊天助手
- 让 Claude Code、Cursor 等 MCP agent 通过接口操作我的 Web 应用

## 场景标签

`数据分析` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L31: Fast Dash inspects your Python function's signature, picks UI components from the type hints and default values, an
> L63: Pass `chat=True` and your callback becomes a streaming chat app — a composer, a
> L275: Pass `mcp_server=True` and your app serves a web UI **and** an MCP server — built on Dash's native MCP (Dash ≥ 4.3

## 星数曲线

```mermaid
xychart-beta
    title "dkedar7/fast_dash 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 129 --> 131
    line [130, 130]
```

2026-12-03 130 → 2027-01-02 130（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8ce218ee6057` · [字段定义](../../DATASET.md)*
