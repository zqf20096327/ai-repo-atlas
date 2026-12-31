# 0xkernveil/BloodTriage

⭐ 4 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/0xkernveil/BloodTriage) · 个人维护

**AI 模型与发布二进制的零下载预检安全扫描器**

本地静态预检工具，输入 Hugging Face/Ollama 链接、本地快照或发布产物，输出检查覆盖、需审查的加载器/模板及未读取字节，生成 JSON 形式的 Model Security BOM。核心机制：仅抓取 manifest 与限界 HTTP Range（77.68 GiB 权重只传 13.92 MiB），不执行被检代码、不运行推理。支持 diff-model 比较修订、lockfile 策略门禁、ELF/PE/Mach-O/ZIP/TAR 二进制检查，提供 MCP 服务器、agent skill 与输出 SARIF 的 GitHub Action。限制：ok 仅覆盖已检数据，选择有文件数与字节预算。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 零下载预检：抓 manifest 与限界 Range，无需 API key、模型运行时或 Ollama daemon
- 零执行检查：不导入代码、不 unpickle、不渲染模板、不运行推理
- diff-model 比较 Hub 提交/Ollama 选择/本地快照并区分新旧告警
- MCP 服务器、agent skill 与 SARIF GitHub Action 两种集成方式

## 适用场景

- 拉取 Hugging Face 或 Ollama 模型前先做一次安全预检
- 升级模型前 diff 比较两个修订，找出模板或加载器变更
- 在 CI 中用 GitHub Action 对模型声明做 SARIF 告警门禁
- 检查发布二进制与压缩包的导入、节权限与签名状态

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: **BloodTriage** is a local preflight scanner for AI model packages and release binaries, written in **Blood**.
> L12: Give it a Hugging Face or Ollama link, a local snapshot or a release artifact. It tells you which files it inspecte
> L63: **Agent skill.** Copy `skills/blood-triage/` into your agent’s skills directory. Ask it to check the exact revision
> L65: **MCP.** Start the zero-dependency stdio server with `python3 -I mcp/blood_triage_mcp.py` after building the CLI. I

## 星数曲线

```mermaid
xychart-beta
    title "0xkernveil/BloodTriage 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `46675670f0bf` · [字段定义](../../DATASET.md)*
