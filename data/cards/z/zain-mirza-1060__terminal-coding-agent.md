# zain-mirza-1060/terminal-coding-agent

⭐ 15 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/zain-mirza-1060/terminal-coding-agent) · 个人维护

**单文件终端 AI 编码助手：给 LLM 文件与 shell 工具**

以单个 Python 文件实现、仅依赖标准库的终端编码助手，通过 OpenRouter chat-completions 端点与 OpenAI 风格 function calling 连接模型。模型在多步自主循环中可读取、写入、编辑、查找文件并执行 shell 命令；安全机制包括敏感路径正则拦截（.env、SSH 密钥等）、彩色 diff 预览加 y/n 确认、命令确认、重试与迭代上限、对话历史裁剪。需要 Python 3.10+ 与 OpenRouter API key，从源码克隆运行，默认模型 Gemini 2.5 Flash Lite。README 提示当前 HTTP 客户端禁用 TLS 证书验证，实际使用前需开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件、零第三方依赖（纯 Python stdlib）
- 文件系统工具：read/write/edit/find_files，编辑前显示彩色 diff 并需确认
- 敏感文件正则拦截与 shell 命令 30 秒超时确认机制
- 每条消息最多 5 次工具调用迭代，失败工具最多 3 次重试

## 适用场景

- 在终端里用自然语言让模型读写和修改代码文件
- 执行 shell 命令前逐一审批的辅助开发流程
- 作为学习 function calling agent 实现的参考源码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: YetAnotherCode is a Cursor/Claude Code-style coding assistant that runs in your terminal. It is written as one Pyth
> L53: |LLM gateway|OpenRouter API|

## 星数曲线

```mermaid
xychart-beta
    title "zain-mirza-1060/terminal-coding-agent 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 15
    line [11, 13, 14, 14]
```

2026-12-30 11 → 2027-01-02 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `14c3ead87869` · [字段定义](../../DATASET.md)*
