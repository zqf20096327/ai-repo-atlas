# WanX609/PhotoMind

⭐ 10 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/WanX609/PhotoMind) · 个人维护 · 中文 README

**供 LLM agent 逐笔作画并导出分层 PSD 的无头绘画引擎**

PhotoMind 提供一个无头绘画引擎（Python 包 impasto），agent 通过 Python、CLI 或 MCP 工具直接分层作画：按 ID 或标签编辑单条笔触而不重绘整图，支持撤销历史、可复用笔刷，并可与外部编辑器交换分层 PSD/OpenRaster 文件。README 给出 Windows x64 + CPython 3.10+ 的 pip 安装命令与示例项目，无需 API key；模型由用户自备（接入 Codex、Claude Code、DeepSeek Harness 等）。Studio 与引擎为 AGPL-3.0-only，插件接口为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 经 Python/CLI/MCP 工具逐笔作画，按 ID/标签编辑单条笔触
- 撤销历史保留，可在 Windows 上继续中断的绘制
- 导出分层 PSD/OpenRaster 并可预览外部回改
- 本地运行绘图引擎，无需 API key

## 适用场景

- 让 Claude Code/Codex 类 agent 直接生成分层绘画项目
- 对已有画作局部移动笔触并保留可撤销编辑
- 在 agent 与 Photoshop 等编辑器间交换分层文件

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L32: - Give your agent Python, CLI or MCP tools to paint directly, without clicking through menus.
> L38: Connect Codex, Claude Code or DeepSeek Harness. Your agent supplies the model. PhotoMind runs the drawing engine lo

## 星数曲线

```mermaid
xychart-beta
    title "WanX609/PhotoMind 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-28", "2027-01-01"]
    y-axis "stars" 7 --> 11
    line [8, 9, 10, 10]
```

2026-12-23 8 → 2027-01-01 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `e38c36e821c4` · [字段定义](../../DATASET.md)*
