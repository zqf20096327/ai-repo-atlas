# loophalt/hukix

⭐ 26 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/loophalt/hukix) · [官网](https://hukix.dev) · 组织维护

**终端编码 agent：一个提示词生成 SEO 就绪的网站与应用**

在终端运行的编码 agent，接收单个提示词后完成项目规划、脚手架选择、文件生成、构建执行、错误自修复，并用内置的 Loophalt 安全扫描器扫描结果。可读取给定 URL 对目标站点做技术栈/SEO 画像后再生成。零依赖，仅用 Python 3.10+ 标准库实现，支持托管与本地共 10 余种模型后端，提供 REPL 会话、子 agent、技能/命令/插件包扩展、离线模式与会话管理，另带从 Claude Code、Codex、Cursor 等其他编码 agent 导入既有配置的功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单提示词完成 plan→scaffold→build→自修复→安全扫描的全流程
- 内置 Anthropic/OpenAI 及 Gemini、DeepSeek、Groq、AWS Bedrock 等 10+ 托管后端与 Ollama/LM Studio/llama.cpp/vLLM 四个本地预设
- --offline 离线模式阻断出站网络并拒绝所有托管 provider
- 支持技能/命令/子 agent/插件包扩展及从 Claude Code、Cursor、Aider 等导入配置

## 适用场景

- 用一句话生成带 SEO 配置的落地页或完整应用
- 离线环境下用本地开源模型做代码生成
- 把已有编码 agent 的配置迁移到本工具
- 生成后自动做安全扫描与代码地图/健康检查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Hukix is a terminal coding agent (Claude Code-style) built around one
> L11: scaffold, writes the files, runs the build, fixes its own errors, scans
> L17: Zero dependencies. Python 3.10+ standard library only. Bring your own

## 星数曲线

```mermaid
xychart-beta
    title "loophalt/hukix 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2027-01-02"]
    y-axis "stars" 2 --> 28
    line [4, 8, 18, 19, 21, 26, 25, 26, 26]
```

2026-12-06 4 → 2027-01-02 26（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `ef55f14dce3b` · [字段定义](../../DATASET.md)*
