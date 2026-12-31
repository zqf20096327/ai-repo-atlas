# ranjan-mohanty/logai

⭐ 14 · Rust · MIT · 推送 2026-11-17 · [GitHub](https://github.com/ranjan-mohanty/logai) · 个人维护

**面向开发者的日志分析 CLI：解析、分组并用 AI 解释错误**

Rust 编写的命令行日志分析工具：自动识别 JSON、纯文本、Apache、Nginx、Syslog 等格式，按归一化动态值聚类相似错误并去重统计，可选接入 LLM 对错误组进行解释并给出修复建议。AI 分析支持并发控制、指数退避重试与本地响应缓存，输出终端报告、交互式 HTML 或机器可读 JSON。安装途径包括安装脚本、Homebrew、Cargo 与预编译二进制；日志分析与 AI 解释两个环节可分离使用（AI 为可选步骤）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多格式日志自动识别与基于模式聚类的错误分组
- 可选接入 OpenAI/Claude/Gemini/Ollama/AWS Bedrock 做错误解释
- 并发 AI 分析（1-20 可配）、指数退避重试与响应缓存
- 支持 MCP 连接外部工具与数据源

## 适用场景

- 排查应用报错时让工具聚类并解释海量错误日志
- CI/CD 流水线中以 JSON 输出与退出码做自动化日志检查
- 本地用 Ollama 免费跑日志错误分析
- 生成 HTML 报告用于分享排查结论

## 场景标签

 · 领域:开发者工具/日志分析

## 证据(README 行号)

> L26: LogAI is a CLI tool that analyzes application logs, groups similar errors, and
> L406: 4. **Analyze** - Uses AI to explain errors and suggest fixes (optional)

## 星数曲线

```mermaid
xychart-beta
    title "ranjan-mohanty/logai 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `2bb5642bcaa8` · [字段定义](../../DATASET.md)*
