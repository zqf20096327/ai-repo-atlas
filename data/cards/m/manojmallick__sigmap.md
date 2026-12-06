# manojmallick/sigmap

⭐ 650 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/manojmallick/sigmap) · [官网](https://sigmap.io/) · 个人维护

**给 AI 编码工具提供确定性代码签名地图与 AI 回答核验**

为代码库生成确定性的签名与证据索引：无 LLM 调用、无嵌入、输出字节稳定，供 AI agent、CI 与评审者核验文件与符号是否真实存在，并减少上下文 token 占用。核心命令含 ask（TF-IDF 文件排序）、verify（核验 AI 回答命名的文件/导入/调用/npm 脚本）、judge 与 weights。支持 38 种语言，零依赖、完全离线，通过适配器输出到多种 AI 助手的上下文文件，并提供 22 个工具的 MCP 服务器与 VS Code/JetBrains/Neovim 扩展。局限：Tier-3 语言符号无行锚点；verify 无法确认方法或选项是否存在。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性签名地图：同仓库输入产出字节一致输出，可在 CI 中 diff 与门禁
- sigmap verify 核验 AI 回答中的文件、导入、反引号调用与 npm 脚本
- 零依赖、无 LLM 调用、无嵌入与向量库，完全离线运行
- 22 个 MCP 按需工具与 copilot/claude/cursor/windsurf 等适配器输出

## 适用场景

- 让 AI 编码助手获取可复现的代码库上下文并减少 token 消耗
- 在 CI 中门禁式核验 AI 生成回答/补丁引用的文件与符号是否真实
- 本地化隐私场景：配合 Ollama/llama.cpp 等本地模型无 API key 使用
- 通过 MCP 服务器让 Claude Code/Cursor 等 client 按需查询代码签名

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L34: SigMap builds a **deterministic, auditable signature-and-evidence map** of your codebase — no LLM calls, no embeddi
> L41: - **Local LLMs:** Ollama, llama.cpp, vLLM (no API keys, full privacy)

## 星数曲线

```mermaid
xychart-beta
    title "manojmallick/sigmap 星数(近 16 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 643 --> 653
    line [644, 646, 648, 647, 648, 647, 648, 650, 652, 651, 650, 651, 652, 651, 650, 650]
```

2026-11-06 644 → 2026-12-06 650（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `c7fbcd1a32d1` · [字段定义](../../DATASET.md)*
