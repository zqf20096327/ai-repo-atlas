# guguzea/MC-AI-Coding-Assistant-Tool

⭐ 157 · HTML · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/guguzea/MC-AI-Coding-Assistant-Tool) · 个人维护 · 中文 README

**给 AI 编程助手用的 Minecraft 模组开发 MCP 知识/工具库**

本地运行的 MCP 服务器（90 个工具）加 CLI 与 Skill 集合，为 Cursor、Claude Code 等 AI 编程助手提供 Minecraft 模组开发的知识与工具链：覆盖 Forge/Fabric/NeoForge/Quilt/LiteLoader/Rift/ModLoader/基岩 8 个加载器与 Paper/Spigot 服务端面的逐版本规则、官方文档向量检索、六层映射互转、崩溃日志分析、脚手架与移植工作流、反编译解析，以及客户端/服务端 driver 的游戏内自测流程。需 Node.js >= 22.5，不配 MCP 时可单独用 CLI。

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

- 8 个加载器 + 2 个服务端面逐版本规则树，经 activate_platform_pack 加载
- 官方文档原文向量检索，按工程精确版本命中对应页
- 六层映射互转与崩溃报告分析（mojang/mcp/yarn/parchment/obfuscated/intermediary）
- 游戏内自测 driver：出截图、qa.log、state.json 的验收流程

## 适用场景

- 让 Cursor/Claude Code 按 MC 具体版本的正确 API 写模组代码
- 把只有 Forge 版的模组经移植分析迁到 Fabric
- 把 crash-report 交给 AI 解析可能原因并分诊
- 注册方块/物品、数据生成等重复劳动交给工作流模板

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
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 142 --> 157
    line [143, 144, 147, 148, 149, 151, 152, 153, 155, 156, 156]
```

2026-11-25 143 → 2026-12-24 156（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b0244ba0bb6f` · [字段定义](../../DATASET.md)*
