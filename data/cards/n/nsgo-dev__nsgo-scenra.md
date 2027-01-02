# nsgo-dev/nsgo-scenra

⭐ 41 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/nsgo-dev/nsgo-scenra) · [官网](https://nsgo.dev/scenra/) · 组织维护 · 中文 README

**通过对话让 AI 助手绘制应用界面与流程图的桌面设计工具**

跨平台桌面应用与流程设计器：以文件夹为单位管理屏幕设计稿与流程图，使用盒子、文本、图标、图片和 Tailwind CSS 类绘制手机、平板与桌面界面，可将设计按应用方式播放演示。核心工作方式是与用户已有的编码代理（如 Claude Code、Codex 等）对话，由其提问确认后写出并重绘 `.scenra` 纯文本文件。支持组件共享、变量与多语言目录、`scenra` 命令行驱动运行中的应用、匿名使用统计（可关闭）。需安装 Go 从源码运行，或使用各平台安装包。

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

- 对话式驱动编码代理生成并重绘屏幕与流程图，每轮助手操作可整体撤销
- 以 Tailwind CSS 类绘制设计，纯文本 .scenra 文件存储，支持 Git 变更查看
- scenra 命令行可从终端、脚本或编码代理驱动运行中的应用
- 内置 Kiln 支持 3D 模型导入、绑定、动画与导出

## 适用场景

- 用自然语言描述应用界面，让助手生成屏幕设计稿
- 对话绘制业务流程图，如订单处理流程
- 将设计以可交互方式播放演示给团队
- 把 .scenra 编辑器嵌入其他 NSGo 应用（scenraview）

## 场景标签

 · 领域:设计/原型工具

## 证据(README 行号)

> L9:  A desktop app and flow designer where you design an app's screens and flow charts by talking with an AI assistant t
> L21: - Talk to a coding agent you already use, such as Claude Code, Codex, pi or CodeBuddy Code; it asks what it needs, 
> L20: - Draw phone, tablet and desktop designs from boxes, texts, icons, images and SVG shaped by Tailwind CSS classes, s

## 星数曲线

```mermaid
xychart-beta
    title "nsgo-dev/nsgo-scenra 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 34 --> 43
    line [35, 37, 38, 39, 42, 41, 40, 41, 41]
```

2026-12-10 35 → 2027-01-02 41（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `9a0519bf374c` · [字段定义](../../DATASET.md)*
