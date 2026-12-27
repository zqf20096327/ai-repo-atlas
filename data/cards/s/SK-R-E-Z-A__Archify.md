# SK-R-E-Z-A/Archify

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/SK-R-E-Z-A/Archify) · 个人维护

**Windows 桌面 AI 编码助手：先规划、审批后执行并验证**

用 Tauri v2 + Rust + React 19 构建的 Windows 桌面应用。用户以自然语言描述改动，Prompt Agent 生成计划并等待批准，随后调用所选编码 CLI 代理执行，运行验证命令并审查结果，未通过则按重试预算循环。核心机制包括审批门控任务、Live Work Graph 可视化、观测与声称结果分离、Windows Job Object 进程树终止、凭据存入 Windows Credential Manager。安装方式为从源码构建 NSIS 安装包，仅支持 64 位 Windows 10/11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 审批门控：计划需用户批准后代理才运行，可附理由拒绝
- 支持任意编码 CLI（自动检测或手动注册）与 OpenAI 兼容端点或 Ollama/LM Studio 本地服务
- Live Work Graph 以树形实时展示计划、步骤、改动文件与审查
- 每代理运行于 Windows Job Object，取消/超时终止全部子进程

## 适用场景

- 让编码代理改代码前先看计划、逐任务审批
- 本地 Ollama 模型无 API key 驱动编码工作流
- 回放和审计代理历史任务的实际文件改动与测试结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: You describe a change in plain words. Archify's **Prompt Agent** turns it into a plan and waits for
> L19: your approval. Only then does the **Coding Agent** (Claude Code, Codex, Aider or any CLI you choose)
> L37: - **Any model.** OpenAI-compatible cloud endpoints, or local servers such as Ollama and LM Studio

## 星数曲线

```mermaid
xychart-beta
    title "SK-R-E-Z-A/Archify 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-27 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `46e556393d39` · [字段定义](../../DATASET.md)*
