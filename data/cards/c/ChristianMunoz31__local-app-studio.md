# ChristianMunoz31/local-app-studio

⭐ 4 · JavaScript · AGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/ChristianMunoz31/local-app-studio) · [官网](https://local-app-studio.vercel.app/) · 个人维护

**Windows 单机低代码工具：用现成部件拼装小型业务应用，数据留本机**

基于 Tauri v2 + Node(Express) + React/Vite 的 Windows 桌面应用，用户在 Studio 中设计页面、表格与菜单，在 Preview 中试运行，数据保存在本机单个 SQLite 文件；本地优先，无账号、无遥测，仅监听 loopback。内置助手（Assistant）默认运行在本地 Ollama 上，Studio 与 Preview 无需它即可工作。公开仓库不含 pro 半区：Prompt 步骤的 AI 助手管线、安装包制作、内置应用许可与云 BYO provider 均为 stub（403 feature_unavailable）。安装为从源码 npm ci/build/start；首次运行桌面 shell 会编译 Rust 壳。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 低代码设计器：页面/表格/菜单部件拼装应用，Preview 即时试运行
- 数据本地化：单 SQLite 文件、无账号无遥测、仅监听 loopback
- 可选内置 Assistant 运行在本地 Ollama，默认不连接托管模型
- 导出、导入、备份与隐私控制不在任何构建中被门控

## 适用场景

- 在单机上搭建并运行自己的小型业务桌面应用
- 数据不出本机的场景下设计表单与数据表
- 搭配本地 Ollama 使用文字描述让助手修改应用（需 pro）

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Local App Studio is a Windows desktop app for making small desktop apps from a set of ready-made parts. You design p
> L5: Under the hood it is a Tauri v2 shell around a Node (Express) server and a React and Vite UI. The optional built-in 

## 星数曲线

```mermaid
xychart-beta
    title "ChristianMunoz31/local-app-studio 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-09"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-04 4 → 2026-12-09 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e77b6e3fc348` · [字段定义](../../DATASET.md)*
