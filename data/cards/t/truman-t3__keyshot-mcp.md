# truman-t3/keyshot-mcp

⭐ 33 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/truman-t3/keyshot-mcp) · 个人维护 · 中文 README

**让 AI Agent 通过 MCP 无头脚本控制 KeyShot 渲染**

面向 KeyShot 用户的 MCP 服务器：AI Agent 通过 19 个工具操作本机已保存的场景副本，包括检查场景、调整材质与相机、嵌入 PNG 预览、批量/队列渲染与导入模型，最终输出 PNG 与 .bip。工作流为检查→预览→确认→渲染，原始场景不覆盖。限制：仅处理已保存场景而非实时 GUI 控制；需本机已安装授权版 KeyShot 且无头脚本支持；仅测试 Windows 11 + KeyShot 14.1；KeyShot 软件与许可不含在内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个 MCP 工具覆盖材质、相机、环境、导入、保存与渲染
- 预览先行流程：keyshot_preview_render 返回嵌入 PNG 后再正式出图
- 批量渲染所有相机与多场景渲染队列
- 附带 MCP Prompt、Resource 与 Agent Skill 辅助配置与诊断

## 适用场景

- 让 Agent 按描述替换产品材质并先看预览再出图
- 批量渲染一个场景的所有已保存相机
- 在 KeyShot 中保存场景后让 Agent 同步最新 .bip 并继续调整
- 不渲染仅导入模型、摆好相机并保存场景副本

## 场景标签

 · 领域:设计/3D渲染工具集成

## 证据(README 行号)

> L33: > **Saved scenes, not realtime GUI control.** KeyShot MCP runs headless on the same
> L99: **Requirements:** Node.js 20+, an MCP-compatible client, and a locally installed,
> L264: |Diagnose and review / 诊断与检查|`keyshot_status`, `keyshot_inspect_scene`, `keyshot_preview_render`, `keyshot_sync_sa

## 星数曲线

```mermaid
xychart-beta
    title "truman-t3/keyshot-mcp 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-11-25", "2026-11-27", "2026-12-08"]
    y-axis "stars" 27 --> 34
    line [28, 29, 30, 31, 32, 33, 33]
```

2026-11-08 28 → 2026-12-08 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `14de13bc0fc9` · [字段定义](../../DATASET.md)*
