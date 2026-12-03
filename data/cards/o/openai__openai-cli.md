# openai/openai-cli

⭐ 1,190 · Go · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/openai/openai-cli) · 组织维护

**给开发者调用 OpenAI REST API 的官方命令行工具**

OpenAI 官方发布的命令行工具，封装 OpenAI REST API 的资源操作：发送 responses/chat 请求、生成并保存图片、上传下载文件、提交与等待 batch、列出模型、管理组织用量等。认证通过 OPENAI_API_KEY/OPENAI_ADMIN_KEY 环境变量提供；支持 Homebrew、预编译二进制、Linux 包管理器与 go install 四种安装方式。输出支持 text/json/jsonl/yaml 格式与 GJSON 字段提取，帮助页与命令探索（openai explore）无需 API key。默认模型为 gpt-6.2-sol，可用 --model 更换。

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

- 覆盖 API 资源的命令结构：responses、images、files、batches、models、admin 等
- 输出格式 text/json/jsonl/yaml 与 --transform GJSON 字段提取
- openai explore 按意图搜索命令，无需 API key
- 提供 CLI skill 供 Codex/Claude Code/Cursor 等 shell agent 安装使用

## 适用场景

- 在终端或脚本中调用 OpenAI API 完成文本生成与图像生成
- 用命令行批量提交 API 请求并等待下载结果
- 将 API 数据导出为 JSON/JSONL 供脚本处理
- 给编码类 agent 安装 CLI skill 使其会使用 OpenAI API 命令

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3:  The official command-line tool for the OpenAI REST API.
> L98: openai responses create --input "Say this is a test"
> L267: The optional OpenAI CLI skill helps a shell agent choose API commands and interpret their output.

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-cli 星数(近 20 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 1107 --> 1197
    line [1142, 1144, 1114, 1154, 1156, 1159, 1163, 1164, 1166, 1168, 1169, 1170, 1177, 1179, 1182, 1183, 1184, 1186, 1188, 1190]
```

2026-10-31 1,142 → 2026-12-03 1,190（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `1e2a7ccfbf63` · [字段定义](../../DATASET.md)*
