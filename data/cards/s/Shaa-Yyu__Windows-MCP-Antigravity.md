# Shaa-Yyu/Windows-MCP-Antigravity

⭐ 3 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/Shaa-Yyu/Windows-MCP-Antigravity) · 个人维护 · 中文 README

**面向 Antigravity 的 Windows 桌面自动化 MCP 服务器与插件**

基于上游 CursorTouch/Windows-MCP v0.8.5 的二次开发项目，为 Google Antigravity 提供 Windows 桌面自动化能力：以 MCP 服务器形式暴露截图、键鼠、窗口、剪贴板、注册表等工具，并提供原生插件包与一键安装/诊断脚本。针对 Antigravity 做了工具去重 Profile 预设、JPEG 紧凑截图编码降低上下文开销、移除启动延迟，以及剪贴板句柄泄漏、中文输入法乱码等 Bug 修复。仅支持 Windows 10/11，需 Python 3.12+。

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

- 三种工具预设（antigravity/desktop-only/full），分别暴露 17/14/20 个工具
- 紧凑 JPEG 截图编码与可配置尺寸，降低多模态上下文负载
- 中文/CJK 输入自动剪贴板粘贴，规避 IME 乱码
- 提供 install.bat、doctor 诊断与 mcp_config.json 生成器

## 适用场景

- 让 Antigravity agent 操作 Windows 桌面应用（截图、点击、输入、窗口管理）
- 需要中文/CJK 输入不乱码的 Windows 桌面自动化
- 控制 agent 可用工具面以降低上下文消耗与误选工具

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L2:  专为 Google Antigravity 深度优化的 Windows 桌面自动化 MCP 服务器与原生插件
> L14: - **优化版 MCP 服务器**（支持 `--profile antigravity` / `desktop-only` / `full`、紧凑 JPEG 截图、零启动睡眠、stdio 纯净度保护、中文/CJK 防输入法乱码自动
> L21: - **原生 Antigravity 插件封装（`plugin/`）**：一次安装即可同时提供 MCP 服务器、工具边界规则（`rules/AGENTS.md`）与渐进式加载技能（`skills/windows-desktop-a

## 星数曲线

```mermaid
xychart-beta
    title "Shaa-Yyu/Windows-MCP-Antigravity 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-15 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `423577516955` · [字段定义](../../DATASET.md)*
