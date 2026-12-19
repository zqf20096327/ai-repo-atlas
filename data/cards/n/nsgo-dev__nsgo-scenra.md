# nsgo-dev/nsgo-scenra

⭐ 39 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/nsgo-dev/nsgo-scenra) · [官网](https://nsgo.dev/scenra/) · 组织维护

**通过对话让 AI 助手绘制应用界面与流程图的桌面设计器**

桌面端设计工具，用户以对话方式让 AI 编码助手（如 Claude Code、Codex）绘制应用的屏幕设计与流程图，结果保存为纯文本 .scenra 文件。支持手机/平板/桌面多平台设计元素（Tailwind CSS 类）、组件复用与变体、设计预演交互、3D 模型（Kiln）处理，侧栏按平台组织屏幕、流程与 Git 变更。提供 macOS/Windows/Linux 安装包、命令行工具 scenra，以及 scenraview Go 包供其他应用嵌入编辑器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话式设计：AI 助手边问边绘制屏幕与流程图
- 纯文本 .scenra 文件格式，配合侧栏 Git 变更展示
- 内置 scenra 命令行，可由脚本或编码 agent 驱动编辑器
- scenraview Go 包可嵌入其他 NSGo 应用；界面含简体中文

## 适用场景

- 用自然语言描述需求，让 AI 画出应用的登录页等界面
- 为业务流程绘制屏幕流转的流程图
- 从 examples/coffee-shop 示例起步设计一个应用原型

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13:  A desktop app and flow designer where you design an app's screens and flow charts by talking with an AI assistant 
> L25: - Talk to a coding agent you already use, such as Claude Code, Codex, pi or CodeBuddy Code; it asks what it needs, 

## 星数曲线

```mermaid
xychart-beta
    title "nsgo-dev/nsgo-scenra 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-19"]
    y-axis "stars" 34 --> 39
    line [35, 37, 38, 38]
```

2026-12-10 35 → 2026-12-19 38（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b80a531c731b` · [字段定义](../../DATASET.md)*
