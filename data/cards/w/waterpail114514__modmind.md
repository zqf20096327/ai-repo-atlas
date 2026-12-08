# waterpail114514/modmind

⭐ 35 · TypeScript · AGPL-3.0 · 推送 2026-11-27 · [GitHub](https://github.com/waterpail114514/modmind) · [官网](https://ether-studio.top/) · 个人维护 · 中文 README

**给 Minecraft 创作者的 AI 辅助桌面开发工作台**

面向 Minecraft 创作者的 Electron 桌面工作台，覆盖灵感整理、AI 协助编码、项目与依赖管理、图像/模型资源制作、整合包导入、构建与游戏内测试。支持 Java 模组（Fabric/Quilt/Forge/NeoForge）、服务端插件、基岩 Add-on 与网易项目。AI 部分包括接入 Codex 的开发工作台、MCP 接入供外部 coding agent 调用，以及基于 Minecraft Mod MCP 的隔离客户端交互测试。2.0 预览版提供 Windows x64 安装包，macOS 需用 1.4 维护版；模型服务按用量计费，不含在开源许可内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 开发工作台接入 Codex，结合文件与文档附件处理任务
- MCP 接入：外部 coding agent 可列出/选择/新建项目并读取工作流
- 支持 Fabric/Quilt/Forge/NeoForge 模组与 Paper/Spigot/Folia/Velocity 插件
- 实验性接入 Minecraft Mod MCP，启动隔离客户端做截图与玩家操作测试

## 适用场景

- 在一个工作区里完成模组代码编写、贴图制作与构建测试
- 导入 Modrinth/CurseForge 整合包并管理模组配置
- 让外部 coding agent 通过 MCP 操作 ModMind 项目
- 为基岩版与网易平台开发 Add-on 项目

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: ModMind 是面向 Minecraft 创作者的桌面工作台。你可以先在灵感台整理想法，再让 AI 协助编写代码、制作资源、处理依赖，并在项目中构建和测试。编辑器、对话、图片、模型、整合包和服务端工具都集中在同一个工作区。
> L52: |**AI 开发工作台**|接入 Codex，结合文件与文档附件处理任务，管理对话、历史恢复与任务状态。|
> L61: - **Java 模组**：Fabric、Quilt、Forge、NeoForge。

## 星数曲线

```mermaid
xychart-beta
    title "waterpail114514/modmind 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-14", "2026-11-15", "2026-11-16", "2026-12-03", "2026-12-08"]
    y-axis "stars" 32 --> 36
    line [33, 34, 33, 34, 35, 35]
```

2026-11-08 33 → 2026-12-08 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1c7310db4c94` · [字段定义](../../DATASET.md)*
