# openai/openai-cli

⭐ 1,207 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/openai/openai-cli) · 组织维护

**OpenAI 官方命令行工具：在终端调用 OpenAI REST API**

OpenAI 官方发布的 CLI，命令结构与 API 资源一一对应，覆盖 responses/chat completions、图像生成、文件上传下载、批处理、向量存储、音频、admin 用量统计等资源。支持 Homebrew、预编译二进制与 Go install 三种安装方式，凭据经 OPENAI_API_KEY/OPENAI_ADMIN_KEY 注入。提供离线 help/explore/doctor、json/jsonl/yaml 输出格式、GJSON 字段提取、本地 tokenize 计数，以及可安装到 Codex/Claude Code 等 coding agent 的 CLI skill。升级默认手动。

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

- 命令按 API 资源组织，覆盖 images/files/batches/vector stores/admin 等
- 离线可用：help、explore 命令发现与 doctor 检查均无需 API key
- 输出格式 json/jsonl/raw/yaml，支持 --transform GJSON 字段提取
- 可打包为 skill 安装到 Codex/Claude Code 等 coding agent

## 适用场景

- 在终端或脚本中直接调用 OpenAI API 完成文本/图像生成
- 批量提交 JSONL 请求并下载批处理结果
- 导出组织与项目用量数据用于运维报表
- 让 coding agent 自动选择并执行 API 命令

## 场景标签

 · 领域:开发者工具/CLI

## 证据(README 行号)

> L3:  The official command-line tool for the OpenAI REST API.
> L148: openai <resource> [subresource...] <command> [flags...]

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-cli 星数(近 19 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1166 --> 1210
    line [1169, 1170, 1177, 1179, 1182, 1183, 1184, 1186, 1188, 1190, 1191, 1193, 1195, 1194, 1198, 1199, 1200, 1203, 1207]
```

2026-11-17 1,169 → 2026-12-16 1,207（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `aac9fa6478b7` · [字段定义](../../DATASET.md)*
