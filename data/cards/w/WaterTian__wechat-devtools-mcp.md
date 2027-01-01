# WaterTian/wechat-devtools-mcp

⭐ 198 · MIT · 推送 2026-12-31 · [GitHub](https://github.com/WaterTian/wechat-devtools-mcp) · [官网](https://pypi.org/project/wechat-devtools-mcp/) · 个人维护 · 中文 README

**让 AI Agent 编译、截图、调试微信小程序的 MCP 服务器**

将微信开发者工具封装为 MCP 服务器并配套 Skill：Agent 可对小程序项目执行编译、生成预览二维码、上传、构建 npm、滚动拼接长截图、多设备对比截图、读取控制台与 CDP 日志、点击/输入/mock wx API 等自动化操作。采用「精简 MCP + 丰富 Skill」结构，服务端仅暴露 7 个聚合工具，10 条 SOP 流程由 Skill 提供，需同时安装。要求真实 AppID（游客 AppID 无法启动自动化），支持 Windows/macOS/Linux（Linux 为社区 Electron 版）。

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

- 长页滚动拼接截图与多设备标注对比图生成
- 7 个聚合工具 + 10 条 SOP 的 Skill 组合结构
- 控制台与结构化 CDP 日志回放、按页面分组、降噪过滤
- 自动化操作含 tap/input/call_method/mock_wx/evaluate

## 适用场景

- 让 AI Agent 逐页巡检小程序并汇总各页报错
- 在小屏、折叠屏、平板设备上批量截图检查布局
- 通过 mock 权限拒绝等方式自动回归测试页面行为

## 场景标签

 · 领域:开发工具/小程序自动化测试

## 证据(README 行号)

> L13: > **Let your AI agent actually see what a WeChat Mini Program does at runtime.** Wraps WeChat DevTools as an MCP se
> L15: > Windows / macOS / Linux (community build), listed in the official MCP Registry. Works with Claude Code, Codex, Cu
> L42: > "Lean MCP + Rich Skill": the server exposes only 7 aggregated tools; workflows and best practices live in the com

## 星数曲线

```mermaid
xychart-beta
    title "WaterTian/wechat-devtools-mcp 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 170 --> 200
    line [172, 173, 174, 175, 178, 177, 178, 179, 181, 183, 185, 187, 188, 190, 192, 193, 197, 198]
```

2026-12-02 172 → 2027-01-01 198（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c4a7538dd39a` · [字段定义](../../DATASET.md)*
