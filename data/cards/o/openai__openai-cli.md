# openai/openai-cli

⭐ 1,209 · Go · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/openai/openai-cli) · 组织维护

**开发者调用 OpenAI REST API 的官方命令行工具**

OpenAI 官方 CLI，按 REST API 资源组织命令，覆盖 Responses、图像生成、文件上传、批处理、向量库、语音、Admin 用量等操作。支持 Homebrew、预编译二进制（Linux/Windows/macOS）与 Go 安装；凭据经环境变量或 profile 管理，多数帮助与探索命令可离线使用；输出格式含 text/json/jsonl/yaml，可用 GJSON transform 抽取字段；另提供可安装到 Codex/Claude Code 等 coding agent 的技能包。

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

- 按 API 资源组织的命令结构，离线可浏览 help 与 explore
- 支持 text/json/jsonl/yaml 输出与 GJSON 字段抽取
- 批处理提交、文件上传下载、向量库与音频等 API 覆盖
- 提供安装到多种 coding agent 的 CLI 技能包

## 适用场景

- 在脚本和 shell 工作流中调用 OpenAI API 生成文本与图像
- 用批量接口提交 JSONL 请求并收集结果
- 以 Admin key 查询组织用量与项目管理
- 让 coding agent 通过技能包正确选用 CLI 命令

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3:  The official command-line tool for the OpenAI REST API.
> L162: openai <resource> [subresource...] <command> [flags...]
> L284: The optional OpenAI CLI skill helps a shell agent choose API commands and interpret their output.

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-cli 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1165 --> 1213
    line [1169, 1170, 1177, 1179, 1182, 1183, 1184, 1186, 1188, 1190, 1191, 1193, 1195, 1194, 1198, 1199, 1200, 1203, 1207, 1209]
```

2026-11-18 1,169 → 2026-12-17 1,209（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9dfb39d536c0` · [字段定义](../../DATASET.md)*
