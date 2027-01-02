# ginkida/gokin

⭐ 113 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ginkida/gokin) · [官网](https://gokin.ginkida.dev) · 个人维护

**终端内开源 AI 编码 CLI：自然语言操作代码、git 与任务**

Go 编写的终端 AI 编码代理，理解代码库并通过自然语言执行文件操作、代码搜索、shell 命令、git 工作流与任务管理。默认接入 GLM，另支持 DeepSeek、Kimi Code 与 Ollama（可离线）。宣称零遥测、代码直连所选服务商；提供 59 个内置工具、MCP 扩展、5 个共享内存的并行 agent、三级权限与沙箱机制。支持 headless/`-p` 模式用于脚本与 CI，输出 json/stream-json，并兼容 Claude Agent SDK 的部分控制帧与 hook 事件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 59 个内置工具并支持 MCP 服务器扩展
- 4 个可选服务商（GLM/DeepSeek/Kimi Code/Ollama），支持离线运行
- headless/-p 模式与 json/stream-json 输出用于自动化和 CI
- 三级权限、沙箱、密钥脱敏与 TLS 1.2+ 等安全机制

## 适用场景

- 在终端用自然语言让 AI 修改代码、跑测试并修复失败
- 在 CI 脚本中用 headless 模式自动化审查 patch
- 通过 Ollama 在离线/隐私敏感环境中使用编码代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11:  AI-powered coding agent for your terminal GLM · DeepSeek · Kimi · Ollama — 100% open source
> L23: Most AI coding tools are closed-source, route your code through third-party servers, and give you zero control over
> L42: |**Gokin + GLM Coding Plan**|Subscription|**Default** — GLM-5.3-Flash, 1M context, low/high/max reasoning and nativ

## 星数曲线

```mermaid
xychart-beta
    title "ginkida/gokin 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-30", "2027-01-02"]
    y-axis "stars" 109 --> 114
    line [110, 111, 112, 111, 112, 113, 113]
```

2026-12-04 110 → 2027-01-02 113（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `39903a731fbc` · [字段定义](../../DATASET.md)*
