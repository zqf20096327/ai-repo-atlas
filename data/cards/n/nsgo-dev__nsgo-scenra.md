# nsgo-dev/nsgo-scenra

⭐ 41 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/nsgo-dev/nsgo-scenra) · [官网](https://nsgo.dev/scenra/) · 组织维护 · 中文 README

**与 AI 助手对话设计应用界面与流程图的桌面工具**

桌面端应用流程设计器：用户与编码代理（如 Claude Code、Codex）对话，助手在达成一致后直接绘制应用的屏幕设计与流程图，保存为纯文本 .scenra 文件。支持手机/平板/桌面三种平台的设计绘制，元素使用 Tailwind CSS 类样式；设计可按应用逻辑交互试玩，并通过组件变体、资源、多语言目录与变量共享。覆盖 macOS、Windows（x64/ARM64）与 Linux，提供英文与简体中文界面、命令行工具与 Go 库（scenraview/flowfile）嵌入方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 与外部编码代理对话并由其绘制屏幕与流程图，保存为纯文本 .scenra 文件
- 设计可按应用方式试玩：点击打开、关闭与切换屏幕
- 跨平台桌面应用，支持 Tailwind CSS 类样式与 3D 模型（Kiln）
- 提供 scenra 命令行驱动运行中的应用，及 Go 包供其他应用嵌入编辑器

## 适用场景

- 通过描述需求让 AI 助手绘制应用的登录页、屏幕原型
- 为业务流程绘制从一屏到另一屏的流程图
- 将 .scenra 设计文件纳入 Git 管理与团队协作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9:  A desktop app and flow designer where you design an app's screens and flow charts by talking with an AI assistant t
> L21: - Talk to a coding agent you already use, such as Claude Code, Codex, pi or CodeBuddy Code; it asks what it needs, 

## 星数曲线

```mermaid
xychart-beta
    title "nsgo-dev/nsgo-scenra 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 34 --> 43
    line [35, 37, 38, 39, 42, 41]
```

2026-12-10 35 → 2026-12-23 41（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `359c185716db` · [字段定义](../../DATASET.md)*
