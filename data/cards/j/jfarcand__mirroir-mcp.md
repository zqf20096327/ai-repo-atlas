# jfarcand/mirroir-mcp

⭐ 435 · Swift · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/jfarcand/mirroir-mcp) · [官网](https://mirroir.dev) · 个人维护

**让 agent 通过 macOS iPhone Mirroring 操控真实 iPhone 的 MCP 服务器**

基于 Rust 的 MCP 服务器，通过 macOS iPhone Mirroring 驱动真实 iPhone，提供 44 个工具（点按、输入、滑动、读屏、听音、启动应用、run_steps）供 MCP 客户端调用。读屏支持本地 OCR（Apple Vision + 端上 YOLO）与 AI vision 两种模式；探索结果可生成 SKILL.md 技能并编译为无 LLM 的确定性回放，可在 CI 中运行并输出 DRIFT 判定。默认只暴露 14 个只读工具，需 macOS 15+ 与一台 iPhone。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 44 个 MCP 工具驱动真实 iPhone，无需 Developer Mode、Xcode 或越狱
- 技能编译为无模型参与的确定性回放，可在 CI 运行并给出 DRIFT 判定
- 读屏双模式：本地 OCR 默认，可选 AI vision
- 默认只读、permissions.json 权限控制、blockedApps 与 kill switch

## 适用场景

- 让编码 agent 在我的 iPhone 上跨应用完成操作
- 把 agent 的一次操作沉淀为可复用技能和 CI 测试
- 用 agent 自动化测试移动端应用的界面流程

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: jfarcand/mirroir-mcp MCP server
> L28: No Developer Mode, no Xcode, nothing installed on the phone. mirroir-mcp drives your iPhone through macOS iPhone Mi
> L50: your agent ──MCP──▶ mirroir ──iPhone Mirroring──▶ your iPhone

## 星数曲线

```mermaid
xychart-beta
    title "jfarcand/mirroir-mcp 星数(近 25 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 251 --> 451
    line [268, 269, 270, 271, 272, 273, 267, 285, 289, 291, 296, 297, 298, 333, 362, 376, 385, 394, 398, 403, 414, 424, 425, 430, 435]
```

2026-10-27 268 → 2026-11-29 435（+167）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `af14f79f0efa` · [字段定义](../../DATASET.md)*
