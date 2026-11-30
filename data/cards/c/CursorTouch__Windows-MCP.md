# CursorTouch/Windows-MCP

⭐ 12,297 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/CursorTouch/Windows-MCP) · 组织维护

**让 AI agent 操控 Windows 系统的 MCP 服务器**

Windows-MCP 是一个以 MCP 服务器形式连接 LLM agent 与 Windows 操作系统的开源项目，提供文件导航、应用控制、窗口/UI 交互、键盘鼠标模拟、QA 测试等工具集。不依赖传统计算机视觉技术或特定微调模型，可搭配任意 LLM 使用（视觉可选）。支持 stdio/SSE/Streamable HTTP 传输，提供登录时后台任务安装方式，兼容 Chrome/Edge/Firefox 的 DOM 模式浏览器自动化。要求 Windows 10/11 与 Python 3.14+，MIT 许可，已上架 PyPI 与 MCP Registry。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供键盘/鼠标操作与窗口/UI 状态捕获的 UI 自动化工具集
- 可搭配任意 LLM，视觉可选，不依赖特定微调模型
- 支持 DOM 模式浏览器自动化（Chrome/Edge/Firefox）
- 支持 stdio/SSE/Streamable HTTP 传输与登录时后台运行

## 适用场景

- 让 Claude Desktop 等 MCP 客户端代替我操作 Windows 应用与文件
- 用 agent 自动执行桌面 UI 的 QA 测试
- 通过自然语言完成浏览器页面的自动化操作

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: **Windows-MCP** is a lightweight, open-source project that enables seamless integration between AI agents and the W
> L52: - **Use Any LLM (Vision Optional)**
> L359: Windows-MCP runs directly on your Windows machine and exposes its tools to the connected MCP client.

## 星数曲线

```mermaid
xychart-beta
    title "CursorTouch/Windows-MCP 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 10018 --> 12504
    line [10524, 10633, 10710, 10779, 10847, 10911, 10225, 11340, 11480, 11520, 11575, 11625, 11670, 11717, 11763, 11834, 11871, 11904, 11949, 11986, 12014, 12061, 12138, 12179, 12224, 12262, 12297]
```

2026-10-28 10,524 → 2026-11-30 12,297（+1,773）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `13f5a0c54897` · [字段定义](../../DATASET.md)*
