# nsgo-dev/nsgo-scenra

⭐ 39 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/nsgo-dev/nsgo-scenra) · [官网](https://nsgo.dev/scenra/) · 组织维护 · 中文 README

**对话式设计应用界面与流程图的桌面工具**

桌面应用与流程设计器：用户通过与编码 agent 对话，由其绘制应用的屏幕设计图与流程图，成果保存为纯文本 .scenra 文件（文件夹形式组织，含 Git 变更展示）。支持手机/平板/桌面三平台设计，元素用 Tailwind CSS 类塑形，可模拟点击切换屏幕预览交互，支持组件变体与槽位共享、3D 模型（内置 Kiln）与多语言资源目录。接入用户已有的编码 agent（如 Claude Code、Codex），另提供 scenra 命令行驱动运行中的实例，发布 macOS/Windows/Linux 安装包，界面含英文与简体中文。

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

- 对话驱动绘制屏幕设计与流程图，保存为纯文本 .scenra 文件
- 接入 Claude Code、Codex、pi、CodeBuddy Code 等已有编码 agent
- scenra 命令行可从终端/脚本驱动运行中的实例
- 内置 Kiln 支持 3D 模型导入、绑定、动画与导出

## 适用场景

- 通过对话快速画出应用界面草图与页面流转图
- 在团队项目中以纯文本文件形式版本化管理设计
- 模拟点击交互预览应用屏幕流程

## 场景标签

 · 领域:设计与原型工具

## 证据(README 行号)

> L11:  A desktop app and flow designer where you design an app's screens and flow charts by talking with an AI assistant 
> L23: - Talk to a coding agent you already use, such as Claude Code, Codex, pi or CodeBuddy Code; it asks what it needs, 

## 星数曲线

```mermaid
xychart-beta
    title "nsgo-dev/nsgo-scenra 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-20", "2026-12-21"]
    y-axis "stars" 34 --> 40
    line [35, 37, 38, 39, 39]
```

2026-12-10 35 → 2026-12-21 39（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c4a521b0ee47` · [字段定义](../../DATASET.md)*
