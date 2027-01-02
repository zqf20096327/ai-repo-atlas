# amd/gaia

⭐ 1,697 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/amd/gaia) · [官网](https://github.com/amd/gaia) · 组织维护

**AMD 出品的本地 PC AI agent 桌面应用与构建框架**

AMD 开源（MIT）的 AI agent，以桌面应用、终端 CLI 形式运行于 Windows、macOS（Apple Silicon）和 Linux，默认使用本地模型（由 Lemonade 启动模型服务器，无需 API key），云模型需用户主动选择。核心引擎 gaiacpp 是小于 35 MB 的原生程序，可嵌入自有应用，并提供 Python 与 C++ SDK。功能覆盖文档问答、文件与代码操作、网页检索、提醒与邮件日历、语音与图像、SKILL.md 技能扩展及 MCP 连接。按内存自动选择模型，8 GB RAM 可运行轻量模式，64/128 GB 可运行完整模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 默认本地模型运行，支持 gaia config 设为 local_ai_only 完全屏蔽云模型
- gaiacpp 单程序小于 35 MB，可作为 OpenAI 兼容服务器或 MCP 服务运行
- 提供 Python/C++ SDK 构建自定义 agent，兼容 Claude Code/Codex 的 SKILL.md 技能格式
- 按内存档位自动匹配模型与功能模式（8/32/64+ GB）

## 适用场景

- 在无网络或隐私要求场景下本地处理文档与代码任务
- 把本地 agent 以 OpenAI 兼容接口或 MCP 嵌入自己的应用
- 用 Python/C++ SDK 构建带文件、shell、搜索工具的自定义 agent

## 场景标签

`编码 Agent` `文档问答` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L93: |**Embed GAIA** in my own app, behind any OpenAI client, MCP or a script|Embed GAIA in your app|
> L96: |**Build my own agent** in Python or C++|Build with GAIA, SDK reference|
> L101: GAIA comes with a ready-made agent you can use right away. You can also build your own, with the same skills and S

## 星数曲线

```mermaid
xychart-beta
    title "amd/gaia 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1666 --> 1699
    line [1668, 1671, 1670, 1672, 1677, 1680, 1681, 1682, 1681, 1684, 1685, 1684, 1685, 1686, 1687, 1690, 1691, 1696, 1695, 1697, 1697]
```

2026-12-04 1,668 → 2027-01-02 1,697（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6159e98141a9` · [字段定义](../../DATASET.md)*
