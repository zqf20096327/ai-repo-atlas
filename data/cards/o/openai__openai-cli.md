# openai/openai-cli

⭐ 1,194 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/openai/openai-cli) · 组织维护

**OpenAI 官方 CLI：在终端调用 OpenAI API**

OpenAI 官方提供的命令行工具，封装 OpenAI REST API，覆盖 responses/chat 补全、图像生成、文件上传下载、批处理、向量存储、音频、本地 tokenizer、admin 用量查询等资源操作。通过环境变量管理 API key，支持多种输出格式（text/json/jsonl/yaml/raw）、GJSON 字段提取与 HTTP 调试。安装方式含 Homebrew、预编译二进制（macOS/Linux/Windows）、Go install 及发行版包；另提供可装入 Codex/Claude Code 等 coding agent 的技能包。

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

- 封装 OpenAI REST API 的完整命令行接口（responses/images/files/batches 等）
- 支持 json/jsonl/yaml/raw 输出格式与 GJSON --transform 字段提取
- 本地 tokenize 命令无需 API 请求即可计 token
- 提供 openai-cli skill 供 Codex、Claude Code、Cursor 等 agent 调用

## 适用场景

- 在终端/脚本中直接调用 OpenAI API 生成文本或图像
- 用批处理接口提交 JSONL 请求并收集结果
- 在 shell 管道中以 JSON 格式导出 API 数据
- 为 coding agent 安装 skill 使其选用正确的 API 命令

## 场景标签

 · 领域:LLM 基础设施/开发者工具

## 证据(README 行号)

> L3:  The official command-line tool for the OpenAI REST API.
> L154: openai <resource> [subresource...] <command> [flags...]
> L269: The optional OpenAI CLI skill helps a shell agent choose API commands and interpret their output.

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-cli 星数(近 22 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1106 --> 1203
    line [1114, 1154, 1156, 1159, 1163, 1164, 1166, 1168, 1169, 1170, 1177, 1179, 1182, 1183, 1184, 1186, 1188, 1190, 1191, 1193, 1195, 1194]
```

2026-11-07 1,114 → 2026-12-07 1,194（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0e7aced8745d` · [字段定义](../../DATASET.md)*
