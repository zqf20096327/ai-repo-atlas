# bekalpaslan/promptline

⭐ 15 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/bekalpaslan/promptline) · [官网](https://promptline.cc) · 个人维护

**全局热键提示词库：开发者一键向 AI 工具粘贴常用 prompt**

面向整天使用编码 agent 的开发者的 Windows 托盘应用：按全局热键 Ctrl+Alt+V 在光标处弹出提示词库，选中即粘贴到当前应用（终端里的 Claude Code/Codex、浏览器里的 ChatGPT、Cursor、PR 评论框等）。提示词以 pack 为单位存储为 JSON 文件，可提交到仓库、由 agent 生成草稿供人工审阅；支持 {clipboard}/{date} 等占位符与运行时填空字段。不运行模型、无遥测、无账号；仅 Windows 10/11，macOS 移植计划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全局热键在光标处弹出提示词库并粘贴，支持 Auto enter 自动回车
- Pack 为普通 JSON 文件，可由 agent 生成草稿、可提交共享
- {clipboard}/{date} 占位符与运行时填空字段、配置参数
- 无遥测无账号，数据全部为本地磁盘上的 JSON 文件

## 适用场景

- 一键回复 coding agent 的计划确认（如粘贴 Go ahead）
- 把常用 prompt 带剪贴板内容粘贴到任意终端、IDE 或浏览器
- 团队通过提交 pack JSON 文件共享提示词库

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L114: a model you configure, and pastes what the model said. Promptline runs no
> L16: A tiny tray app for developers who run coding agents all day. Hit the

## 星数曲线

```mermaid
xychart-beta
    title "bekalpaslan/promptline 星数(近 2 点)"
    x-axis ["2026-12-07", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-07 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `71ae6fcdf276` · [字段定义](../../DATASET.md)*
