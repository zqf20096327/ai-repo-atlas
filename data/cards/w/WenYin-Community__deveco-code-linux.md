# WenYin-Community/deveco-code-linux

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/WenYin-Community/deveco-code-linux) · 组织维护 · 中文 README

**HarmonyOS 开发的终端 AI Agent，免 IDE 完成构建调试**

基于开源项目 OpenCode 扩展开发的终端 AI Agent 工具，面向 HarmonyOS 开发，覆盖代码编写、编译构建、设备运行、文档查阅、运行时调试与 ArkTS 问题修复。通过集成官方 Command Line Tools（无需 DevEco Studio）、Hvigor、HDC 完成构建与设备调试；内置 Build/Plan/Goal 三种 Agent 模式与 SDD 工作流，并提供设计稿转 ArkTS 代码的 Skill。本仓库仅分发 Linux x64/arm64 压缩包；不提供 Previewer，也不启用系统级命令沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 集成官方 HarmonyOS Command Line Tools，无需 DevEco Studio IDE
- Build/Plan/Goal 三种 Agent 模式与 SDD 五阶段工作流
- hmos-design-to-arkts Skill 将 Figma/Pixso/MasterGo 设计稿转为 ArkTS 页面代码
- 兼容 OpenCode 的 Skill、MCP、Plugin 扩展方式

## 适用场景

- 在 Linux 终端中用对话完成 HarmonyOS 工程创建、增量开发与编译修复
- 把 UX 设计稿一键转换为可运行的多设备适配 ArkTS 页面
- 通过命令行在模拟器或真机上运行应用并收集设备日志调试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  面向 HarmonyOS 开发场景的 AI Agent 工具。
> L62: DevEco Code 是一款面向 HarmonyOS 开发场景的 AI Agent 工具，支持代码编写、编译构建、设备运行、文档查阅、运行时调试及 ArkTS 问题修复等能力。
> L64: DevEco Code 基于开源项目 OpenCode 扩展开发，保留了 OpenCode 的终端交互、配置体系、 Provider / MCP / Skill / Plugin 等能力，并针对 HarmonyOS 工程增加了 C

## 星数曲线

```mermaid
xychart-beta
    title "WenYin-Community/deveco-code-linux 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `f85949a93706` · [字段定义](../../DATASET.md)*
