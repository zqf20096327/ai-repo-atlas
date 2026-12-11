# Shpik-code/ai-screen

⭐ 7 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Shpik-code/ai-screen) · 个人维护 · 中文 README

**让 AI agent 在你已打开的桌面窗口里读取文本、点击与输入的 Windows/Linux 工具**

ai-screen 让 AI agent 操作用户当前打开的任意窗口（Chrome、Excel、Telegram、桌面应用等）：通过无障碍 API 以纯文本（约 0.15 秒）读取按钮、字段与标签，agent 按标签点击和输入，图表与自绘应用回退到截图与 OCR。每次接触窗口前需用户一次性点击 Allow 授权，带高亮边框限定作用范围，Ctrl+Alt+Q 随时停止，空闲 10 分钟自动结束。以 Claude Code skill、MCP server 或 CLI 三种方式接入，支持 Windows 10/11 与 Linux（X11），无 macOS 与 Wayland。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过无障碍 API 将窗口内容转为文本标签列表，单元素约 10 tokens，无需每步截图
- 每窗口一次性授权 + 高亮边框限定 + Ctrl+Alt+Q 热停 + 10 分钟空闲超时
- 支持 Claude Code skill、MCP server（uvx/pip）与任意带 shell 的 agent 三种接入方式
- 限制 agent 按键组合（Win/Alt+Tab/Alt+F4），拒绝点击弹出的其他窗口与授权对话框

## 适用场景

- 让 agent 在已有登录态的桌面应用里填单、保存并高亮结果
- 通过自然语言让 agent 在自己的 Chrome 里搜索商品、加购并汇报总价
- 为图表演示或自绘界面的旧应用提供 OCR+截图方式的自动化操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Windows 10/11 and Linux (X11). It plugs into Claude Code as a skill, into anything that speaks MCP
> L25: through the accessibility API (the same one screen readers use), so ai-screen gives the agent a plain

## 星数曲线

```mermaid
xychart-beta
    title "Shpik-code/ai-screen 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-11"]
    y-axis "stars" 4 --> 8
    line [5, 7, 7]
```

2026-12-03 5 → 2026-12-11 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `9b6ea7d5fd7d` · [字段定义](../../DATASET.md)*
