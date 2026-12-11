# Nolanlaw/mapgis-local-agent

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/Nolanlaw/mapgis-local-agent) · 个人维护 · 中文 README

**地质制图本机 MCP 服务：让 AI Agent 驱动 MapGIS 6.7 做专业制图**

以 MCP 服务、Python SDK 与 CLI 三种形态暴露 21 个工具（hybrid 表面），让 Claude Code、Cursor、Codex、Antigravity 等 Agent 客户端在本机完成 MapGIS 6.7 的文件编辑、拓扑造区、地质图 DRC/LVS 审图（GB/T 958-2015、DZ/T 0179-2025）、注记避让、钻孔剖面成图与跨软件格式导出（ArcGIS Pro/Surpac/CorelDRAW）。通过 MapPlan IR 声明式计划、SHA-256 原件守卫、不可变 CAS 与事务围栏保证可复现与原件安全；支持纯无头开源模式，无需安装 MapGIS 即可运行部分功能，完整原生功能需绑定本机正版 MapGIS 6.7。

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

- 21 工具 hybrid 表面，tools/list Token 由约 74,260 降至约 4,155（-94.4%）
- GB/T 958-2015 与 DZ/T 0179-2025 DRC/LVS 审图，违规点输出 300 dpi 局部放大与差异热图
- SHA-256 守卫 + 不可变 CAS + 事务围栏，零原件覆写
- 6 个免注册 COM 库穿透原厂 6.7，支持 ArcGIS Pro/Surpac/CorelDRAW/QGIS/GeoSciML 交接包

## 适用场景

- 让 Agent 对地质图件做拓扑造区与国标 DRC/LVS 全链路审图
- 根据钻孔 CSV 数据端到端生成勘探线剖面与综合柱状图
- 多图幅接边检查与缝合后导出到 ArcGIS Pro/Surpac/CorelDRAW
- 不安装 MapGIS 的环境下使用无头模式做文件编辑与审图

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **让 Claude、Cursor、Codex 或 Antigravity 安全、可复现、不抢占桌面地完成专业 MapGIS 工作——MCP 上下文开销直降 94.4%（`259 KB → 14.5 KB`），MapGIS-Benc
> L12:  MCP
> L53: > “请帮我把 `https://github.com/Nolanlaw/mapgis-local-agent.git` 克隆到一个短路径目录（例如 `D:\MapGIS-Agent`），检查我电脑上是否装有 MapGIS 6.7

## 星数曲线

```mermaid
xychart-beta
    title "Nolanlaw/mapgis-local-agent 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a627b7ceda2a` · [字段定义](../../DATASET.md)*
