# Andante-Assai/Askit.

⭐ 14 · Python · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Andante-Assai/Askit.) · 个人维护 · 中文 README

**Agent 生成 ManimGL 场景的本地可视化显示窗口**

Askit. 是一个本地桌面显示器，用于呈现外部 agent 生成的 ManimGL 场景。外部 agent 通过 MCP 服务器（stdio，提供 scene_health/scene_state/execute_scene_code 工具）或本机 HTTP API（127.0.0.1:8765，Bearer token 鉴权）提交场景代码，窗口保留相机、时间线、播放与交互控制。README 明确不含内置聊天或模型供应方，依赖上游 ManimGL；Bullet 物理集成需另行获取仓库中未包含的 askit_physics_py 原生模块，LaTeX 内容需本地 LaTeX 安装。Windows 提供启动脚本，需 Python 3.11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP（stdio）或本机 HTTP API 接收 agent 提交的场景代码
- 桌面窗口保留相机、时间线、播放与交互控制
- Bearer token 鉴权，HTTP 服务绑定 localhost

## 适用场景

- 让 MCP 客户端（如 AI agent）生成并在窗口中实时呈现数学/物理场景
- 通过 HTTP API 以脚本方式向场景添加对象并查询场景状态

## 场景标签

 · 领域:开发工具/可视化

## 证据(README 行号)

> L10: Askit. is a local visual display for agent-generated ManimGL scenes. An external agent supplies code through MCP or
> L34: The included MCP server uses stdio and connects to a **running** Askit display. Set the same token and port in both
> L50: Tools: `scene_health`, `scene_state`, and `execute_scene_code(code)`. For example, `self.add(Circle())` adds a circ

## 星数曲线

```mermaid
xychart-beta
    title "Andante-Assai/Askit. 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-22", "2026-12-23", "2026-12-29"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-11-30 12 → 2026-12-29 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `dc041435d8da` · [字段定义](../../DATASET.md)*
