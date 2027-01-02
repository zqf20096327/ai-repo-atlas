# wuxutian2-bot/skill-dock

⭐ 9 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/wuxutian2-bot/skill-dock) · 个人维护 · 中文 README

**Windows 灵动岛式 AI Agent Skill 管理：扫描、翻译与跨 Agent 安装**

面向 Windows 10/11 x64 的桌面灵动岛工具（Tauri 2 + Rust + TypeScript，约 6 MB 单文件便携），用于发现、检查、复用、安装和管理本机 AI Agent skills。扫描 10+ 个 Agent 目录并跨 Agent 去重合并，解析 SKILL.md 与 _meta.json；复用本地 gh CLI 认证解析技能的上游 GitHub 仓库并拉取完整 README；内置无需 API key 的中文翻译（Bing/MyMemory，可选配置 OpenAI 兼容 API）；支持跨 Agent 安装（独立复制或 NTFS junction）、提示词复制与安全删除。UI 与安装向导目前为简体中文。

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

- 扫描 10+ Agent 目录，解析 SKILL.md 并跨 Agent 去重合并
- 复用本地 gh CLI 认证解析上游 GitHub 仓库与完整 README
- 无需 API key 的内置中英翻译与持久缓存
- 跨 Agent 安装支持独立复制或 NTFS junction，安装时不执行脚本

## 适用场景

- 统一查看和管理分散在多个 Agent 目录下的 skills
- 把一个 Agent 的 skill 安装到另一个 Agent 复用
- 将英文 skill 文档翻译为中文后浏览

## 场景标签

 · 领域:开发者工具/Agent 生态

## 证据(README 行号)

> L5: **SkillIsland** (*Skill 灵动岛*) is a lightweight (~6 MB single-file portable) Windows desktop **Dynamic Island** utili
> L33: 1. **Multi-Agent Scanning, Deduplication, Search & Filtering**:
> L49:  - For persistent cross-agent installation, click **Install to Other Agents**. Installation reads local files direc

## 星数曲线

```mermaid
xychart-beta
    title "wuxutian2-bot/skill-dock 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 10
    line [4, 8, 9, 9]
```

2026-12-24 4 → 2027-01-02 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f34bad5968d3` · [字段定义](../../DATASET.md)*
