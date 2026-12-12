# 27painter/swnx-switch

⭐ 3 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/27painter/swnx-switch) · 个人维护 · 中文 README

**让 AI 读取与互转 SolidWorks/NX 零件并做公差校验**

通过 SolidWorks COM 与 NX NXOpen 官方 API 驱动本机安装的 CAD 软件，把 .sldprt/.prt 零件读成中性 JSON 模型，经 Parasolid（优先）或 STEP（回退）在两种原生格式间转换，每次转换后对比源/结果并输出 pass/warn/fail 判定与双语报告。提供 CLI、双击菜单、MCP stdio 服务器（8 个工具，含异步任务）与 DSH 插件交付给 AI 客户端。限制：不解析闭源二进制格式，不保留参数化特征树；需 Windows 与有效的 SW/NX 许可。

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

- 读零件为 AI 可读的中性 JSON 模型（质量属性、特征树、草图、曲面摘要）
- 每次转换后 16 项公差校验并输出 pass/warn/fail 判定
- 8 个 MCP 工具供任意 AI 客户端调用，支持异步后台任务
- Parasolid 优先路由，转换失败不静默降级为网格

## 适用场景

- 把 SolidWorks 零件转成 NX 格式并确认几何未变
- 让 AI 客户端通过 MCP 读取零件信息并执行转换
- 转换后自动生成几何一致性校验报告

## 场景标签

 · 领域:CAD/工程软件互操作

## 证据(README 行号)

> L141: ## 5. AI integration: MCP and skill
> L148: python -m swnx_switch.ai.mcp_server
> L8: official APIs (COM / NXOpen), reads a part into a neutral JSON model, exchanges it through

## 星数曲线

```mermaid
xychart-beta
    title "27painter/swnx-switch 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `97edd4bfaa1f` · [字段定义](../../DATASET.md)*
