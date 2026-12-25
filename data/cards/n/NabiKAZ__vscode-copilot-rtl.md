# NabiKAZ/vscode-copilot-rtl

⭐ 34 · JavaScript · GPL-3.0 · 推送 2026-11-07 · [GitHub](https://github.com/NabiKAZ/vscode-copilot-rtl) · 个人维护

**给 VS Code Copilot Chat 面板加 RTL 排版的扩展**

一个 Visual Studio Code 扩展，为 GitHub Copilot Chat 面板添加从右到左（RTL）排版：按段落/列表/标题/表格单元格自动判定 RTL 或 LTR，代码块保持 LTR；支持整区切换方向、自定义字体与字号行距、状态栏快捷菜单，并捆绑 Vazirmatn 字体作为回退。通过 VS Code Marketplace 安装或 .vsix 手动安装，也提供开发者控制台粘贴脚本的免安装用法；卸载前需先运行 Disable 命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按段落自动判定 RTL/LTR，适配波斯语与英语混排
- 捆绑 Vazirmatn 字体，系统未安装也可用
- 状态栏菜单即时切换方向/字体/字号，无需重载
- 代码块与结果编辑器保持 LTR

## 适用场景

- 用波斯语与 Copilot Chat 对话时修正阅读方向
- 波斯语、阿拉伯语、希伯来语等 RTL 语言的 VS Code 使用者
- 自定义聊天区字体与排版

## 场景标签

 · 领域:开发工具/编辑器扩展

## 证据(README 行号)

> L3: A Visual Studio Code extension that adds **Right-to-Left (RTL)** support to the GitHub Copilot Chat panel — optimize
> L7: - **Automatic direction per paragraph** — each paragraph, list item, heading, table and table cell gets its own RTL/

## 星数曲线

```mermaid
xychart-beta
    title "NabiKAZ/vscode-copilot-rtl 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-19", "2026-12-25"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-26 32 → 2026-12-25 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `5f0121957871` · [字段定义](../../DATASET.md)*
