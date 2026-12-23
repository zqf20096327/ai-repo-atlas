# appergb/Qwen4-8G-Turbo

⭐ 97 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/appergb/Qwen4-8G-Turbo) · [官网](https://drive.google.com/drive/folders/1bb7ycUwhioXovh3XWQbGbYdIGDiNJ3cL) · 个人维护 · 中文 README

**8GB 显存 Windows 本地 35B 模型推理服务与 OpenAI 兼容网关**

面向消费级 8GB 显存 Windows 电脑的本地 LLM 推理引擎：通过便携包运行 Qwen4-35B-A3B（无审查版），提供 OpenAI Responses 兼容接口（默认端口 8051）、SHA-256 多 Key 鉴权与租户隔离，内置 Agent 前缀缓存、上下文独立配置文件与 16 图视觉滑窗。安装方式为网盘/HF 下载便携包后运行 PowerShell 脚本解压，免装 Python/CUDA；源码已按路线图合入 main 分支。文档及后续代码采用 Apache 2.0 协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 OpenAI Responses API 兼容网关（/v1/responses 及多 Key Bearer 鉴权）
- Agent 前缀缓存，README 标称 99.80% 命中率
- 上下文长度经 config/context.txt 独立配置，默认 256K
- 零依赖便携包，免装 Python/CUDA，桌面快捷方式一键启停

## 适用场景

- 在 8GB 显存游戏本上本地运行 35B 级模型
- 给 Cline/Roo Code 等编程 Agent 提供本地推理后端
- 断网环境下运行本地 AI 服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L46: > - **服务架构升级**：重构为纯 OpenAI **Responses API (`POST /v1/responses` 及 `/openai/v1/*`)** 生产网关（已移除 `/v1/chat/completions
> L105:     A["客户端 / AI Agent<br/>Cline · Roo Code · OpenCode<br/>Continue · Cherry Studio"] -->|"OpenAI Responses API<br/
> L113: - **🔒 100% 本地隐私与无审查自由**：所有推理与数据完全留存在你的个人电脑本地，断网可用、零云端上传、无内容审查限制、无按量计费焦虑。

## 星数曲线

```mermaid
xychart-beta
    title "appergb/Qwen4-8G-Turbo 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1 --> 105
    line [9, 19, 20, 32, 89, 97]
```

2026-12-18 9 → 2026-12-23 97（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `7f738ec3db02` · [字段定义](../../DATASET.md)*
