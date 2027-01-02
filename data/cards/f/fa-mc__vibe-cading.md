# fa-mc/vibe-cading

⭐ 11 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/fa-mc/vibe-cading) · [官网](https://vibe-cading.ai) · 个人维护

**面向 AI agent 的参数化 Code-CAD 零件生成库**

基于 build123d/OpenCASCADE 的 Python 参数化 CAD 库，提供 100+ 带类型注解的机械零件生成器（ISO 齿轮、同步带传动、紧固件、乐高 Technic、卡扣/铰链等），内置打印机/耗材公差标定档案、DfAM-FDM 可打印性检查与零 FEA 结构检查，导出 .3mf/.step 并嵌入 Manufacturing Intent 契约。通过 MCP server（stdio）暴露给 Claude Code、Cursor 等 MCP 客户端，附带 agent 工作流与工程技能文件，供 AI agent 确定性组装硬件模型。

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

- 100+ typed 机械零件生成器，索引于 engine_api.json 并经 MCP server 暴露
- 闭环 B-Rep 可打印性检查（dfam_check）与结构检查（structural_check）
- 公差标定档案（fdm_standard/resin_precise/cnc/petg）可按打印机/耗材覆写
- STEP 文件逆向重建为参数化代码，体积误差约 1%（boolean_diff/surface_diff）

## 适用场景

- 让 AI coding agent 通过 MCP 生成可直接切片的参数化 3D 打印零件
- 生成带标定公差的齿轮、紧固件、乐高 Technic 等机械组件
- 对现有 STEP 文件做参数化重建并做打印/结构校验
- 为 Python maker 提供可复现的参数化 CAD 工作流

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3:  Engineering-grade parametric Code-CAD built for AI agents.
> L43: - **Compose verified B-Rep primitives, don't hallucinate from scratch.** 100+ typed classes built from real size ta
> L67: pip install "vibe-cading[mcp]"     # + stdio MCP server for AI agents

## 星数曲线

```mermaid
xychart-beta
    title "fa-mc/vibe-cading 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-30 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `40b1a653dac0` · [字段定义](../../DATASET.md)*
