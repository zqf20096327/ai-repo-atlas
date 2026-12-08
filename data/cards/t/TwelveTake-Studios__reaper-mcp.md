# TwelveTake-Studios/reaper-mcp

⭐ 129 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/TwelveTake-Studios/reaper-mcp) · [官网](https://twelvetake.com) · 组织维护

**让 AI 助手通过 MCP 控制 REAPER 的混音/母带/MIDI 服务器**

Model Context Protocol 服务器，提供 189 个工具使 MCP 兼容的 AI 助手可操作 REAPER：音轨/FX/路由/自动化/MIDI 编辑/标记/测量等，并包含侧链压缩、母带链等一键多步工作流工具。架构为 Lua 桥接脚本在 REAPER 内运行，服务器通过文件邮箱交换 JSON 通信，无需网络配置；测量功能依赖附带 JSFX 分析插件。要求 REAPER 7.79 内验证通过、Python 3.10+。服务器发布于 PyPI，可用 uvx/pipx 启动，桥接脚本支持 ReaPack 或手动安装。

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

- 189 个工具覆盖 FX、路由、自动化、MIDI、测量等制作环节
- 侧链压缩/母带链/并行压缩等一键多步工作流工具
- 文件邮箱通信，无需网络配置与端口
- AI 的每次编辑记录为 REAPER 可撤销的命名步骤

## 适用场景

- 用自然语言指挥 AI 完成混音与母带处理操作
- 通过 AI 批量编辑 MIDI 音符（量化、人性化、转调）
- 让 AI 读取响度、真峰等测量数据辅助制作

## 场景标签

 · 领域:音乐制作/DAW 工具

## 证据(README 行号)

> L13: TwelveTake REAPER MCP is a Model Context Protocol server that enables AI assistants to control REAPER for mixing, m
> L59: - REAPER (any recent version; full live suite green through **REAPER 7.79**)
> L60: - Python 3.10+ (for the MCP server)

## 星数曲线

```mermaid
xychart-beta
    title "TwelveTake-Studios/reaper-mcp 星数(近 15 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 102 --> 129
    line [104, 107, 109, 110, 114, 115, 116, 117, 119, 120, 123, 125, 126, 127, 127]
```

2026-11-08 104 → 2026-12-08 127（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8520d70b67b2` · [字段定义](../../DATASET.md)*
