# openai/openai-cli

⭐ 1,200 · Go · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/openai/openai-cli) · 组织维护

**OpenAI API 的官方命令行客户端，覆盖请求/批处理/管理**

面向 OpenAI REST API 的官方 CLI，用 Go 构建。命令按 API 资源组织，覆盖 responses/images/files/batches/vector stores/audio 等调用，含管理员密钥的组织用量查询、离线 token 计数、JSON/JSONL/YAML 输出格式与 GJSON 字段提取、HTTP 调试与凭据管理。支持 Homebrew、预编译二进制和 go install 安装，并附带可安装到 codex/claude-code 等 shell agent 的技能包。升级默认手动进行。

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

- 按 API 资源组织的命令结构，help 离线可用且无需 API key
- JSONL/JSON/yaml 输出格式与 GJSON 字段提取，便于脚本管道
- 本地 tokenize 命令离线计数 token
- 可选 CLI skill 安装到 codex、claude-code、cursor 等 agent

## 适用场景

- 在脚本和管道中调用 OpenAI API 并解析结构化输出
- 提交批量请求并等待下载结果
- 用管理员密钥查询组织用量与项目管理
- 让 shell 编码 agent 学会使用 OpenAI API 命令

## 场景标签

 · 领域:开发者工具/API 客户端

## 证据(README 行号)

> L3:  The official command-line tool for the OpenAI REST API.
> L265: The optional OpenAI CLI skill helps a shell agent choose API commands and interpret their output.

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-cli 星数(近 20 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1161 --> 1202
    line [1164, 1166, 1168, 1169, 1170, 1177, 1179, 1182, 1183, 1184, 1186, 1188, 1190, 1191, 1193, 1195, 1194, 1198, 1199, 1199]
```

2026-11-13 1,164 → 2026-12-12 1,199（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `8886350d9959` · [字段定义](../../DATASET.md)*
