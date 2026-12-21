# xKnockOut/Atlas-IDE-Expert

⭐ 18 · Pascal · MIT · 推送 2026-12-18 · [GitHub](https://github.com/xKnockOut/Atlas-IDE-Expert) · 个人维护

**RAD Studio 插件：代码分析重构增强，MCP 让 AI 助手接入 IDE**

面向 RAD Studio（Delphi/Object Pascal）的 IDE 插件，替换内置 Code Insight，提供 412 条检查规则的静态分析、代码补全、导航、重构、表单支持、测试与调试辅助。后端为自研 LSP 语言服务器 AtlasServer，可脱离 IDE 作为 linter 运行，也可作为 MCP 服务器供 Claude Code 等 AI 助手通过 build_project 等工具操作构建与打开的文件。2.0 起为核心包加 15 个按需安装的模块包，从 release 页下载安装包或从源码构建。要求 Delphi 12 及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 412 条检查规则的静态代码分析，支持基线、抑制与批量修复
- 基于自研 LSP 服务器，可独立于 IDE 运行为 linter 或 MCP 服务器
- MCP 接口允许 AI 助手触发构建并修改打开的文件（Atlas.IDE.Assistants 模块）
- 核心包 + 15 个可按需启停的模块包架构

## 适用场景

- 给 Delphi 项目补充静态规则检查与代码度量
- 让 Claude Code 通过 MCP 在 IDE 内触发构建和修改文件
- 替换内置 Code Insight 获得基于项目使用频率的补全

## 场景标签

 · 领域:开发工具/IDE 插件

## 证据(README 行号)

> L7: Atlas is an expert for RAD Studio (Delphi/Object Pascal). It replaces the built-in Code Insight with its own windows
> L55: |`Atlas.IDE.Assistants`|AI assistants: builds through `build_project` and changes to open files by MCP clients, own

## 星数曲线

```mermaid
xychart-beta
    title "xKnockOut/Atlas-IDE-Expert 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-21"]
    y-axis "stars" 7 --> 19
    line [8, 10, 11, 13, 16, 17, 18, 18]
```

2026-11-22 8 → 2026-12-21 18（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `cdfd01c1b6f5` · [字段定义](../../DATASET.md)*
