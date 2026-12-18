# guguzea/MC-AI-Coding-Assistant-Tool

⭐ 153 · HTML · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/guguzea/MC-AI-Coding-Assistant-Tool) · 个人维护 · 中文 README

**给 AI 编程助手用的 Minecraft 模组开发 MCP 知识/工具库**

本地运行的 MCP 服务器（stdio，89 个工具）与 Skill 库，供 Cursor、Claude Code 等 AI 编程助手在编写 Minecraft 模组时调用。覆盖 8 个加载器（Forge/Fabric/NeoForge/Quilt/LiteLoader/Rift/ModLoader/基岩）与 2 个服务端面（Paper/Spigot），提供逐版本规则树、官方文档向量检索、六层映射互转、崩溃日志分析、脚手架、Gradle 诊断、移植工作流、反编译与游戏内自测等工具。前置要求 Node.js >= 22.5；写盘等操作经用户确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 加载器 + 2 服务端面的逐版本规则与官方文档向量检索
- 六层映射互转（mojang/mcp/yarn/parchment/obfuscated/intermediary）与崩溃日志分析
- 移植工作流：先分析路径与风险再执行 Forge↔Fabric 移植
- 游戏内自测 driver：输出截图、qa.log、state.json 作为验收凭据

## 适用场景

- 让 AI 编程助手按目标 Minecraft 版本的正确 API 生成模组代码
- 把 crash-report 交给 AI 解析可能原因
- 把只有 Forge 版的模组移植到 Fabric
- 构建前做资源审计与发布前检查

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: ### 一个跑在本地的 MCP知识/工具库：一站式MC模组解决方案
> L36: 让 AI 编程助手（Cursor / Claude Code 等）能更好地编写 Minecraft 模组的完整工具包：消除知识陈旧、API 版本混淆、构建系统复杂、映射不一致等结构性障碍，覆盖从编写到测试模组的全流程。
> L51: **想手动装 / 装坏了要修**：唯一说明书是 AUTO_SETUP.md（Step 0-pre 校验旧路径 → Step 0 识别宿主 → Step 2 编译 → Step 4 按宿主生成配置 → Step 5 重载并验收）；服

## 星数曲线

```mermaid
xychart-beta
    title "guguzea/MC-AI-Coding-Assistant-Tool 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-16", "2026-12-18"]
    y-axis "stars" 140 --> 154
    line [141, 142, 143, 144, 147, 148, 149, 151, 152, 153, 153]
```

2026-11-19 141 → 2026-12-18 153（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `08cc358c8499` · [字段定义](../../DATASET.md)*
