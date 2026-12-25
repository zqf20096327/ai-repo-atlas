# dkedar7/fast_dash

⭐ 130 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/dkedar7/fast_dash) · [官网](https://docs.fastdash.app) · 个人维护

**把 Python 函数一键变为交互式 Web 应用的库**

Fast Dash 通过 @fastdash 装饰器检查函数签名，根据类型提示与默认值自动挑选 UI 组件（文本框、滑块、上传、Plotly 图表等），并将函数体绑定为回调，生成并运行 Plotly Dash 应用。支持 chat=True 构建流式聊天界面（不内置 LLM 提供商）、tabbed 多函数应用、steps 多步向导、depends_on 级联输入与 Mosaic 布局。mcp_server=True 可在同一端口挂载 MCP 服务器供 agent 驱动。安装用 pip，MIT 许可，文档在 docs.fastdash.app。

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

- 装饰器从类型提示推断 UI 组件，约五行代码生成 Dash 应用
- chat=True 生成流式聊天应用，不绑定 LLM 提供商
- mcp_server=True 暴露 MCP 接口，agent 可读取并操作应用
- 支持 tabbed 多函数、steps 向导、级联输入与 Mosaic 布局

## 适用场景

- 把已有 Python 函数快速变成可分享的网页工具
- 构建数据/模型演示界面而不写前端代码
- 让 Claude Code/Cursor 等 agent 通过 MCP 检查并操作应用
- 搭建多步骤表单向导或带聊天的仪表盘

## 场景标签

 · 领域:开发工具/Web 应用框架

## 证据(README 行号)

> L3:  Turn any Python function into a web app with a single decorator ⚡
> L31: Fast Dash inspects your Python function's signature, picks UI components from the type hints and default values, an

## 星数曲线

```mermaid
xychart-beta
    title "dkedar7/fast_dash 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 129 --> 131
    line [130, 130]
```

2026-11-26 130 → 2026-12-25 130（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0c8704a56b39` · [字段定义](../../DATASET.md)*
