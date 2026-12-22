# wwzhuang01/toki

⭐ 3 · Swift · MIT · 推送 2026-12-13 · [GitHub](https://github.com/wwzhuang01/toki) · [官网](https://wwzhuang01.github.io/toki/) · 个人维护 · 中文 README

**macOS 菜单栏本地 AI 编码 token 用量与成本仪表盘**

纯 Swift 6/SwiftUI 编写的 macOS 菜单栏应用，约 2.8 MB，自动读取本地 AI 编码工具的历史记录目录（Claude Code、Codex、Antigravity、OpenCode），无需登录、Cookie 或 API key。按消息块去重、增量扫描缓存与 FSEvents 监听统计 Today/7天/30天 的 token、请求与预估花费（基于 LiteLLM 公开价格表，USD/CNY），支持按工具开关、JSON CLI 输出与自定义配置。以 .dmg 安装包提供，也可从源码构建（需 macOS 14+、Swift 6）。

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

- 免账号免 API key，直接读取本地工具历史目录并按消息块去重统计
- 四通道 token 明细与基于 LiteLLM 价格表的 USD/CNY 成本及缓存节省估算
- Swift Charts 交互式趋势图（Tokens/Cost/Requests）与悬停分解提示
- 内置 CLI 可输出结构化 JSON，供 SketchyBar/Raycast/脚本使用

## 适用场景

- 一览本地 AI 编码工具的当日/近 7 天/近 30 天 token 消耗
- 按 API 标准价格估算订阅式工具的等效花费
- 把用量 JSON 接入 SketchyBar、Raycast 或 shell 脚本

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L25: **Toki** (*Token* + Japanese *時 / Toki*, meaning *time / moment*) sits quietly in your macOS menu bar and tracks yo
> L41: No logins, browser cookies, or API keys required. Toki reads local history directly from standard tool directories:
> L143: MIT

## 星数曲线

```mermaid
xychart-beta
    title "wwzhuang01/toki 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `19f595ba7ebc` · [字段定义](../../DATASET.md)*
