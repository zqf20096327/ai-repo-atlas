# WaterTian/wechat-devtools-mcp

⭐ 198 · MIT · 推送 2026-12-31 · [GitHub](https://github.com/WaterTian/wechat-devtools-mcp) · [官网](https://pypi.org/project/wechat-devtools-mcp/) · 个人维护 · 中文 README

**把微信开发者工具封装为 MCP server，让 AI agent 编译、截图、调试小程序**

将微信开发者工具包装为 MCP server，并附带一个含 11 个 SOP 的 companion Skill，使 Claude Code、Codex、Cursor、Trae 等 MCP 客户端以及 Muse、Grok Bot 等个人 agent 能对微信小程序执行编译、预览二维码生成、上传、整页长截图（滚动拼接、多设备对比）、读取控制台/CDP 日志、点击输入等自动化操作。服务器仅暴露 7 个聚合工具，工作流放在 Skill 中，要求同时安装两者。前置条件包括微信开发者工具 2.x/1.06.x、真实 AppID（游客 AppID 无法自动化）与 Node.js ≥ 18。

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

- 7 个聚合 MCP 工具覆盖 IDE 管理、构建、自动化、日志、截图、导航、文件读取
- 整页长截图：滚动拼接、识别固定页头页脚、多设备并排对比图
- companion Skill 提供 11 个 SOP 与故障排查表，要求与 server 一同安装
- 支持 Windows/macOS/Linux（Linux 为社区 Electron 构建，已收录于官方 MCP Registry）

## 适用场景

- 让 AI agent 逐页检查小程序报错并截取整页截图
- 用自然语言驱动小程序 UI 自动化测试（点击、输入、mock wx API）
- AI 辅助小程序的编译排错、预览与上传发布流程
- 多设备布局回归检查，生成并排对比图

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: > **Let your AI agent actually see what a WeChat Mini Program does at runtime.** Wraps WeChat DevTools as an MCP se
> L15: > Windows / macOS / Linux (community build), listed in the official MCP Registry. Works with Claude Code, Codex, Cu
> L42: > "Lean MCP + Rich Skill": the server exposes only 7 aggregated tools; workflows and best practices live in the com

## 星数曲线

```mermaid
xychart-beta
    title "WaterTian/wechat-devtools-mcp 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 170 --> 200
    line [172, 173, 174, 175, 178, 177, 178, 179, 181, 183, 185, 187, 188, 190, 192, 193, 197, 198, 198]
```

2026-12-03 172 → 2027-01-02 198（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0d42fdf96eec` · [字段定义](../../DATASET.md)*
