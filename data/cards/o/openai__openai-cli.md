# openai/openai-cli

⭐ 1,186 · Go · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/openai/openai-cli) · 组织维护

**OpenAI API 官方 CLI，命令行调用 REST API**

OpenAI 官方的命令行工具，按 API 资源组织命令，覆盖响应生成、图像生成、文件上传下载、批处理、向量存储、音频与本地 tokenizer 等任务。认证通过 OPENAI_API_KEY 环境变量，帮助无需 API key；输出默认可读文本，支持 json/jsonl/yaml/raw 格式与 GJSON --transform 字段提取。安装途径包括 Homebrew、预编译二进制（macOS/Linux/Windows）、Linux 发行版包与 go install。另提供可选的 CLI skill，供 shell 编码 agent 选择命令与解读输出。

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

- 按 API 资源组织的命令结构：responses、images、files、batches、admin 等
- 多格式输出（json/jsonl/yaml/raw）与 --transform GJSON 字段提取
- 预编译二进制覆盖 macOS/Linux/Windows 多架构，附 SHA-256 校验流程
- 提供可安装到 Codex/Claude Code 等 agent 的 CLI skill

## 适用场景

- 在终端发送 API 请求、生成图像、管理文件与批处理任务
- 脚本中用 jsonl 输出配合 jq 处理 API 数据
- 为 shell 编码 agent 配置 OpenAI API 命令使用技能

## 场景标签

 · 领域:开发者工具/API 客户端

## 证据(README 行号)

> L3:  The official command-line tool for the OpenAI REST API.
> L154: openai <resource> [subresource...] <command> [flags...]

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-cli 星数(近 20 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 1107 --> 1193
    line [1137, 1142, 1144, 1114, 1154, 1156, 1159, 1163, 1164, 1166, 1168, 1169, 1170, 1177, 1179, 1182, 1183, 1184, 1186, 1186]
```

2026-10-29 1,137 → 2026-12-01 1,186（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a4ff1d62a9a2` · [字段定义](../../DATASET.md)*
