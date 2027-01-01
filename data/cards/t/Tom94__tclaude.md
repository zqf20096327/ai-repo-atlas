# Tom94/tclaude

⭐ 16 · Python · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Tom94/tclaude) · 个人维护

**给开发者的 Claude 终端聊天 CLI：直接在命令行对话与集成 AI 输出**

专为 Anthropic Claude 设计的终端聊天工具：支持可恢复会话、扩展思考、工具调用、内置联网搜索与服务端代码执行、文件上传分析，以及本地/远程 MCP 服务器接入。用户可通过管道把 Claude 输出集成到 unix 工作流（如生成 commit message）。默认连接 Anthropic 官方 API，也可配置任何 Anthropic 兼容端点；自定义工具只需在 Python 文件中实现函数。会话以 JSON 保存，配置基于 TOML。通过 pip 安装，需设置 ANTHROPIC_API_KEY。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交互式聊天：可恢复会话、扩展思考、工具调用
- 内置联网搜索、代码执行与文件分析（-f 上传 PDF/图片）
- 支持远程与本地 MCP 服务器，几行 Python 即可实现自定义工具
- 自动缓存与自定义系统提示词（roles/*.md）

## 适用场景

- 在终端直接与 Claude 对话并恢复历史会话
- 用管道把 Claude 集成到 unix 脚本工作流（如自动写 commit message）
- 上传 PDF 或图片请求摘要、识别
- 通过 MCP 服务器扩展 Claude 的本地/远程工具能力

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: Unlike other tools that aim to support all kinds of LLMs, **tclaude** is designed specifically for Claude.
> L12:  - MCP server support (both remote and local)
> L101: **tclaude** can connect to any Anthropic-compatible endpoint.

## 星数曲线

```mermaid
xychart-beta
    title "Tom94/tclaude 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-03 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ed7298f9ff8b` · [字段定义](../../DATASET.md)*
