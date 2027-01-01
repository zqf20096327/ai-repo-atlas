# Hearmeman24/ComfyGen

⭐ 34 · Python · MIT · 推送 2026-08-31 · [GitHub](https://github.com/Hearmeman24/ComfyGen) · 个人维护

**面向 AI agent 的 CLI：在 RunPod 上运行 ComfyUI 工作流**

一个以 agent 为主要使用者的命令行工具：将 ComfyUI API 格式的工作流提交到 RunPod serverless 端点，自动上传本地文件到 S3、轮询任务状态并返回结构化 JSON 结果。附带 SKILL.md 技能文件供 Claude Code 等 agent 通过自然语言调用。提供任务提交/查询/取消、从 CivitAI 与 HuggingFace 下载模型到网络卷、模型列表与配置管理命令。需要 RunPod 账户、S3 兼容存储与 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全部命令输出结构化 JSON，无交互提示，附 --help 供 agent 自发现
- SKILL.md agent 技能文件，agent 可提交工作流/下载模型/管理端点
- 自动检测 LoadImage 节点并上传本地文件到 S3，按 MD5 内容寻址去重
- 从 CivitAI/HuggingFace 下载模型直接落到 RunPod 网络卷

## 适用场景

- 让 Claude Code 等编码 agent 通过自然语言提交图像/视频生成工作流
- 按需将 CivitAI LoRA 或 HF checkpoint 下载到 RunPod 网络卷
- 在 shell 脚本中用 jq 组合调用工作流并提取输出 URL

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **An agentic CLI for running ComfyUI workflows on RunPod serverless.** Designed to be used by AI coding agents (Clau
> L24: 1. Detects local file references in your workflow and uploads them to S3
> L253: All commands output JSON to **stdout**. Human-readable progress goes to **stderr**. This makes comfy-gen composabl

## 星数曲线

```mermaid
xychart-beta
    title "Hearmeman24/ComfyGen 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-31", "2027-01-01"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-12-21 33 → 2027-01-01 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a162d546e4d2` · [字段定义](../../DATASET.md)*
