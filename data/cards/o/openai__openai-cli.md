# openai/openai-cli

⭐ 1,199 · Go · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/openai/openai-cli) · 组织维护

**OpenAI 官方命令行工具：在终端调用 OpenAI REST API**

面向需要在终端/脚本中调用 OpenAI REST API 的用户，命令按 API 资源组织，覆盖 responses、images、files、batches、vector stores、audio、admin 等。支持 Homebrew、预编译二进制（Linux/Windows/macOS）与 Go 安装，升级默认手动。提供离线命令探索（无需 API key）、多格式输出（json/jsonl/yaml/raw）、GJSON 字段提取、本地 token 计数、批处理任务提交与结果下载，并可安装 CLI skill 供编码 agent 使用。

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

- 命令按 API 资源组织，覆盖 responses/images/files/batches/vector stores/audio/admin
- 离线 explore 命令搜索与 --format json/jsonl/yaml/raw 输出及 GJSON 字段提取
- 本地 tokenize 命令计数文本，无需 API 请求
- 提供 CLI skill 供 Codex/Claude Code/Cursor 等 agent 安装使用

## 适用场景

- 在 shell 脚本中调用 OpenAI API 并解析 JSON 结果
- 提交批量请求文件并等待下载结果
- 管理员预览和创建项目、查看组织用量
- 让编码 agent 借助 CLI skill 调用 OpenAI API

## 场景标签

 · 领域:开发者工具/API 客户端

## 证据(README 行号)

> L3:  The official command-line tool for the OpenAI REST API.
> L15: > Looking for the coding agent? Use Codex CLI.
> L17: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-cli 星数(近 21 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1160 --> 1202
    line [1163, 1164, 1166, 1168, 1169, 1170, 1177, 1179, 1182, 1183, 1184, 1186, 1188, 1190, 1191, 1193, 1195, 1194, 1198, 1199, 1199]
```

2026-11-12 1,163 → 2026-12-11 1,199（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e6cdd4291eda` · [字段定义](../../DATASET.md)*
