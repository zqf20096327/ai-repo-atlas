# nsgo-dev/nsgo-scenra

⭐ 38 · Go · MIT · 推送 2026-12-15 · [GitHub](https://github.com/nsgo-dev/nsgo-scenra) · [官网](https://nsgo.dev/scenra/) · 组织维护 · 中文 README

**与 AI 助手对话设计应用界面与流程图的桌面工具**

一款跨平台桌面应用与流程设计器：用户以对话方式描述应用，接入的编码代理（如 Claude Code、Codex、pi、CodeBuddy Code）提出问题并在确认后绘制屏幕设计与流程图，结果保存为纯文本 .scenra 文件。设计元素由 Tailwind CSS 类描述，支持组件共享、资源目录、多语言与变量模式；设计可按应用逻辑点击播放。需已登录编码代理方可使用助手；提供安装包、curl/powershell 脚本安装及 Go 源码运行方式，MIT 许可。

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

- 通过对话让编码代理生成并绘制屏幕与流程图，文件为纯文本 .scenra 格式
- 支持 Claude Code、Codex、pi、CodeBuddy Code 等编码代理接入
- 设计可用 Tailwind CSS 类描述，含组件变体、插槽与多模式变量
- 提供 scenra 命令行，可由脚本或代理驱动运行中的应用

## 适用场景

- 用自然语言起草应用的登录页等界面设计
- 把业务流程画成流程图并保存到项目仓库
- 与团队共享可 Git 追踪的纯文本设计文件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11:  A desktop app and flow designer where you design an app's screens and flow charts by talking with an AI assistant 
> L23: - Talk to a coding agent you already use, such as Claude Code, Codex, pi or CodeBuddy Code; it asks what it needs, 

## 星数曲线

```mermaid
xychart-beta
    title "nsgo-dev/nsgo-scenra 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17"]
    y-axis "stars" 34 --> 39
    line [35, 37, 38, 38]
```

2026-12-10 35 → 2026-12-17 38（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `61b580e36a9c` · [字段定义](../../DATASET.md)*
