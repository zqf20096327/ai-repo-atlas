# WaterTian/wechat-devtools-mcp

⭐ 179 · MIT · 推送 2026-12-15 · [GitHub](https://github.com/WaterTian/wechat-devtools-mcp) · [官网](https://pypi.org/project/wechat-devtools-mcp/) · 个人维护 · 中文 README

**把微信开发者工具封装为 MCP，让编辑器内 AI 编译调试小程序**

以 MCP Server + Skill 两者配套的形式，将微信开发者工具封装为 7 个聚合工具（IDE 生命周期、构建发布、自动化交互、日志采集、长图截图、页面跳转、文件读取），使编辑器内的 AI 能完成小程序的编译、预览、调试与自动化测试闭环；配套 Skill 提供 9 条 SOP 与故障手册。前置要求微信开发者工具 2.x/1.06.x、Node.js ≥ 18、uv，通过 uv tool install 安装，支持 Windows 与 macOS，已上架官方 MCP Registry。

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

- 7 个聚合工具覆盖编译、预览、上传、自动化交互与运行时日志
- 长图截图自动滚动拼接整页并识别固定头尾
- 「瘦 MCP + 胖 Skill」：9 条 SOP 与工具速查在配套 Skill 中
- CDP 结构化日志可回放采集前的历史并按页面去噪

## 适用场景

- 让编辑器里的 AI 代为编译、预览和上传小程序
- 用 AI 执行点击、输入、mock wx API 等自动化测试
- 对小程序做全页面巡检与异常排查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9:  wechat-devtools-mcp：让编辑器里的 AI 直接编译、预览、调试、自动化测试小程序
> L11: > 把微信开发者工具封装为 MCP 服务，让编辑器里的 AI 直接完成小程序的**编译、预览、调试、自动化测试**闭环。Windows / macOS，已上架官方 MCP Registry。
> L146: |`wechat_ide`|IDE 生命周期与环境诊断 `open` `login` `is_login` `close` `quit` `status`|

## 星数曲线

```mermaid
xychart-beta
    title "WaterTian/wechat-devtools-mcp 星数(近 14 点)"
    x-axis ["2026-11-17", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 166 --> 180
    line [167, 170, 171, 170, 171, 172, 173, 174, 175, 178, 177, 178, 179, 179]
```

2026-11-17 167 → 2026-12-16 179（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `08577b95844c` · [字段定义](../../DATASET.md)*
