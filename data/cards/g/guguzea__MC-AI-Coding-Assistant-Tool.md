# guguzea/MC-AI-Coding-Assistant-Tool

⭐ 153 · HTML · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/guguzea/MC-AI-Coding-Assistant-Tool) · 个人维护 · 中文 README

**让 AI 编程助手更好编写 Minecraft 模组的 MCP 知识/工具库**

以本地 MCP 服务器与 CLI 形式运行的知识/工具库，供 Cursor、Claude Code 等 AI 编程助手接入，覆盖 8 个模组加载器与 Paper/Spigot 服务端面的逐版本规则、官方文档向量检索、六层映射互转、崩溃日志分析、脚手架与代码生成工作流、跨版本移植及游戏内自测（输出截图、qa.log、state.json）。安装需 Node.js ≥ 22.5（部分版本需 --experimental-sqlite 启动），提供 Agent 引导安装与手动安装说明；写盘等高风险操作要求用户确认（人在环）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个加载器 + 2 个服务端面的逐版本规则与 89 个 MCP 工具
- 官方文档按版本向量检索与六层映射互转（mojang/mcp/yarn/parchment 等）
- 崩溃日志分析、跨版本移植路径分析与移植工作流
- 游戏内自测流程，出截图、qa.log、state.json 才算通过

## 适用场景

- 用 AI 编程助手从零编写 Forge/Fabric/NeoForge 模组
- 把只有 Forge 版的模组移植到 Fabric
- 把 crash-report 交给 AI 解析可能原因
- 开发 Paper/Spigot 服务端插件时检索 API 签名

## 场景标签

`代码生成` `编码 Agent` `语义搜索` · 领域:编码与开发

## 证据(README 行号)

> L5: ### 一个跑在本地的 MCP知识/工具库：一站式MC模组解决方案
> L36: 让 AI 编程助手（Cursor / Claude Code 等）能更好地编写 Minecraft 模组的完整工具包：消除知识陈旧、API 版本混淆、构建系统复杂、映射不一致等结构性障碍，覆盖从编写到测试模组的全流程。
> L51: **想手动装 / 装坏了要修**：唯一说明书是 AUTO_SETUP.md（Step 0-pre 校验旧路径 → Step 0 识别宿主 → Step 2 编译 → Step 4 按宿主生成配置 → Step 5 重载并验收）；服

## 星数曲线

```mermaid
xychart-beta
    title "guguzea/MC-AI-Coding-Assistant-Tool 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-16", "2026-12-17"]
    y-axis "stars" 140 --> 154
    line [141, 142, 143, 144, 147, 148, 149, 151, 152, 153, 153]
```

2026-11-18 141 → 2026-12-17 153（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7999907ae1d5` · [字段定义](../../DATASET.md)*
