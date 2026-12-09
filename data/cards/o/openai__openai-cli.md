# openai/openai-cli

⭐ 1,198 · Go · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/openai/openai-cli) · 组织维护

**开发者用的 OpenAI API 官方命令行工具**

OpenAI REST API 的官方 CLI，命令结构与 API 资源一一对应，覆盖 responses/chat、图像生成、文件上传下载、批处理、向量库、音频、admin 用量查询等操作。支持 Homebrew、预编译二进制、Linux 发行版包与 go install 四种安装途径。无需 API key 即可离线浏览命令帮助；凭据通过环境变量或 profile 管理。输出格式可选 json/jsonl/raw/yaml，支持 GJSON 字段提取与流式诊断调试，另提供供编码 agent 使用的 CLI skill 安装机制。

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
- 四种安装途径：Homebrew、预编译二进制、Linux 发行版包、go install
- 离线命令探索（openai explore）与本地 tokenize 计数，无需 API key
- 提供 CLI skill 供 Codex/Claude Code/Cursor 等 agent 调用

## 适用场景

- 在终端/脚本中直接调用 OpenAI API 完成文本与图像生成
- 提交批量请求并在完成后下载结果
- 通过 admin 命令查询组织用量与项目管理
- 为编码 agent 安装 skill 使其选择并解读 API 命令

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The official command-line tool for the OpenAI REST API.
> L168: openai <resource> [subresource...] <command> [flags...]

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-cli 星数(近 21 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 1152 --> 1202
    line [1156, 1159, 1163, 1164, 1166, 1168, 1169, 1170, 1177, 1179, 1182, 1183, 1184, 1186, 1188, 1190, 1191, 1193, 1195, 1194, 1198]
```

2026-11-10 1,156 → 2026-12-09 1,198（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `cd46dbef7852` · [字段定义](../../DATASET.md)*
