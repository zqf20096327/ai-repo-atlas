# openai/openai-cli

⭐ 1,210 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/openai/openai-cli) · 组织维护

**OpenAI 官方 CLI：通过命令行调用 Responses、图像、语音等 API**

OpenAI REST API 的官方命令行工具，命令按 API 资源组织，覆盖 responses、chat completions、images、files、batches、vector stores、audio、admin 等。提供离线命令浏览、shell 补全、多输出格式（text/json/jsonl/yaml）、本地 token 计数，以及供 coding agent 使用的 skill 安装方式。认证依赖 OPENAI_API_KEY；升级默认手动，需重新执行安装步骤。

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

- 覆盖 Responses/图像/文件/批量/向量库/语音等 API 资源的命令
- explore 命令目录与 help 无需 API key、可离线使用
- 支持 --format json/jsonl/yaml 与 GJSON --transform 字段提取
- 提供 skill 可装进 Codex、Claude Code、Cursor 等 coding agent

## 适用场景

- 在 shell 脚本中调用 OpenAI API 并解析 JSON 结果
- 上传 JSONL 文件批量提交请求并下载结果
- 管理员预览和创建项目、查看组织用量
- 让 coding agent 借助 skill 选用正确的 API 命令

## 场景标签

 · 领域:LLM 基础设施/API 工具

## 证据(README 行号)

> L3:  The official command-line tool for the OpenAI REST API.
> L159: Commands follow the API's resources:

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-cli 星数(近 20 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1166 --> 1214
    line [1170, 1177, 1179, 1182, 1183, 1184, 1186, 1188, 1190, 1191, 1193, 1195, 1194, 1198, 1199, 1200, 1203, 1207, 1209, 1210]
```

2026-11-19 1,170 → 2026-12-18 1,210（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `85921c20a9ff` · [字段定义](../../DATASET.md)*
