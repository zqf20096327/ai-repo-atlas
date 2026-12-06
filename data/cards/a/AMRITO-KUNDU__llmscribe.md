# AMRITO-KUNDU/llmscribe

⭐ 83 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/AMRITO-KUNDU/llmscribe) · [官网](https://llmscribe.vercel.app) · 个人维护

**为 AI 编码代理提供跨平台结构化文件系统操作的 MCP 服务器**

LLMScribe 将代理访问代码库的 shell 命令替换为 14 个结构化操作：项目树映射、字面搜索、按行读文件、批量读取、依赖追踪、Git diff、原子写入与精确替换编辑，全部以 JSON 输出并保证跨操作系统一致。同一核心提供 MCP 服务器、CLI 与 Python 库三种形态，含路径防护、密钥脱敏、上下文窗口控制（--depth/--max-tokens/--compress）与 .gitignore 语义。仅 diff 功能需要 Git。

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

- 14 个操作在 MCP 服务器、CLI 与 Python 库间保持一致
- 读写共用路径防护：禁绝对路径、`..`、符号链接与项目外访问，写入原子化
- Python/JS/Java/Go/Rust/C++ 的导入与反向依赖追踪
- 默认脱敏 API 密钥与连接串凭据；本地运行，无网络访问与遥测

## 适用场景

- 让 Claude Code/Cursor 等代理以结构化方式浏览和修改代码库
- 控制大仓库进入上下文窗口的内容量
- 为自研代理工具提供确定性的文件读写接口

## 场景标签

 · 领域:AI 编码工具/开发者工具

## 证据(README 行号)

> L16: **The filesystem layer for AI agents.**
> L18: An agent uses LLMScribe to read a project, search it, trace its dependencies and change it — with the same operatio

## 星数曲线

```mermaid
xychart-beta
    title "AMRITO-KUNDU/llmscribe 星数(近 21 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-06"]
    y-axis "stars" 38 --> 87
    line [42, 44, 47, 50, 53, 55, 60, 64, 66, 72, 74, 72, 71, 72, 75, 77, 80, 81, 82, 83, 83]
```

2026-11-10 42 → 2026-12-06 83（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `29cc725b11a6` · [字段定义](../../DATASET.md)*
