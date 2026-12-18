# WaterTian/wechat-devtools-mcp

⭐ 183 · MIT · 推送 2026-12-17 · [GitHub](https://github.com/WaterTian/wechat-devtools-mcp) · [官网](https://pypi.org/project/wechat-devtools-mcp/) · 个人维护 · 中文 README

**让 AI agent 编译、截图、调试微信小程序的 MCP server**

将微信开发者工具封装为 MCP server 并附配套 Skill：提供 7 个聚合工具（IDE 生命周期、编译/预览/上传、自动化操作、日志捕获、长截图、导航、文件读取），agent 可借此运行时查看小程序页面、读取控制台与 CDP 日志、模拟点击输入与 mock wx API。配套 Skill 内置 10 个 SOP 工作流。需本机安装微信开发者工具并开启服务端口，支持 Windows/macOS/Linux（Linux 为社区构建），需真实 AppID 才能启动自动化。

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

- 长页滚动拼接截图与多设备并排对比图
- 运行时日志捕获：console 与 CDP 日志、按页面分组过滤噪声
- 自动化：tap/input/call_method/mock wx/执行任意 JS
- "Lean MCP + Rich Skill"：7 个工具 + 10 个 SOP 工作流

## 适用场景

- 让 AI agent 自主遍历小程序页面并汇总各页报错
- 多设备尺寸下检查布局断裂并生成对比图
- 通过 mock 权限拒绝等场景做集成测试
- 自然语言驱动编译并定位编译错误

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10:  wechat-devtools-mcp: let your AI agent compile, preview, take long-page screenshots of, debug and automate WeChat 
> L41: > "Lean MCP + Rich Skill": the server exposes only 7 aggregated tools; workflows and best practices live in the com
> L176: |`wechat_ide`|IDE lifecycle and diagnostics `open` `login` `is_login` `close` `quit` `status` `devices` `set_devic

## 星数曲线

```mermaid
xychart-beta
    title "WaterTian/wechat-devtools-mcp 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 166 --> 184
    line [167, 170, 171, 170, 171, 172, 173, 174, 175, 178, 177, 178, 179, 181, 183]
```

2026-11-19 167 → 2026-12-18 183（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8600c154e033` · [字段定义](../../DATASET.md)*
