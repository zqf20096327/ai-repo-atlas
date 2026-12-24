# openai/openai-cli

⭐ 1,216 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/openai/openai-cli) · 组织维护

**OpenAI 官方命令行工具：调用 REST API 完成生成/图像/语音等任务**

OpenAI 官方发布的命令行工具，将 REST API 的资源映射为命令组，支持 responses、chat completions、图像生成、文件上传、批处理、向量库、语音等操作。提供 Homebrew、预编译二进制（Linux/Windows/macOS）和 Go 源码三种安装方式。离线可用的 explore 命令检索命令目录，`--format json/jsonl/yaml` 支持脚本解析，admin 命令通过独立的 OPENAI_ADMIN_KEY 管理组织用量。另提供可选 skill 安装包，供 shell 编码 agent 选择命令与解读输出。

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

- openai explore 离线浏览/搜索命令目录，不执行所选命令
- --format json/jsonl/yaml 与 --transform GJSON 字段提取，便于脚本处理
- 批处理（batches）提交、等待与结果下载一体化命令
- 提供 openai-cli skill 供 Codex/Claude Code 等 agent 安装使用

## 适用场景

- 在终端或脚本中调用 OpenAI API 生成文本、图像与语音
- 用批处理提交大量请求并下载结果
- 管理员查看组织用量与项目配置
- 让编码 agent 通过 skill 正确调用 OpenAI CLI 命令

## 场景标签

`图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3:  The official command-line tool for the OpenAI REST API.
> L107: openai responses create --input "Say this is a test"
> L286: The optional OpenAI CLI skill helps a shell agent choose API commands and interpret their output.

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-cli 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1179 --> 1219
    line [1182, 1183, 1184, 1186, 1188, 1190, 1191, 1193, 1195, 1194, 1198, 1199, 1200, 1203, 1207, 1209, 1210, 1211, 1213, 1215, 1216, 1216]
```

2026-11-25 1,182 → 2026-12-24 1,216（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bbebe2117af7` · [字段定义](../../DATASET.md)*
