# songguomix/ConeCode

⭐ 33 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/songguomix/ConeCode) · [官网](https://github.com/songguomix/ConeCode/releases/latest) · 个人维护 · 中文 README

**面向开发者的桌面 AI 编码工作台，支持证据驱动的 RSI**

基于 Electron/React/TypeScript 的跨平台桌面应用，将多模型对话、文件树、代码编辑器、集成终端、Git 变更审查与 worktree、浏览器预览、桌面操作、长期记忆和插件市场整合在单一应用中。核心机制是四种 agent 模式，其中 RSI 模式通过冻结目标向量、外部验证命令、单模块候选项编辑与血统归档实现有界自改进；另有 Autopilot 自动创建并验证项目。通过安全策略岛提供 3 种审批模式与 macOS 沙盒，支持扫码手机远程接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种 agent 模式：Standard/Goal/Orchestrate/RSI
- RSI 模式使用外部冻结指标与验证级联，禁止削弱安全边界
- 42 个内置 agent 工具，MCP 服务器与 DSH 插件工具自动桥接
- 五层项目隔离长期记忆，支持 Google Drive 同步与 E2E AES-256-GCM 加密

## 适用场景

- 在桌面环境内完成代码修改、diff 审查与提交流程
- 对迭代型工程目标运行有界 RSI 自改进循环
- 用 Autopilot 从项目想法无人值守地构建并验证项目
- 通过 MCP 服务器和 DSH 插件扩展 agent 工具集

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: ConeCode is a cross-platform desktop AI coding workspace built with **Electron, React, TypeScript, Vite, Tailwind CS
> L17: - **Four agent modes**: Standard for one-off tasks, Goal for long measurable deliverables, Orchestrate for conducto
> L22: - **Extensible ecosystem**: 9 built-in plugins (including GitHub Sync/Release/Reply, Aegis AISearch lookalike-domai

## 星数曲线

```mermaid
xychart-beta
    title "songguomix/ConeCode 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-12-09"]
    y-axis "stars" 23 --> 34
    line [24, 25, 27, 32, 33, 33]
```

2026-11-10 24 → 2026-12-09 33（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `d19ab0092cad` · [字段定义](../../DATASET.md)*
