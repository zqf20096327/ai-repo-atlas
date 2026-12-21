# yushui2022/Moltskin-Browser

⭐ 244 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/yushui2022/Moltskin-Browser) · [官网](https://github.com/yushui2022/Moltskin-Browser/releases) · 个人维护 · 中文 README

**多账号与 AI Agent 用的反检测指纹浏览器**

基于对 Chromium 159 打 10 个 C++ 补丁构建的开源反检测指纹浏览器，每个配置文件在物理隔离环境中运行，具备独立的硬件/Canvas/WebGL/WebRTC 指纹、独立 cookies 与独立代理。既可作为可视化桌面多账号浏览器，也可通过 MCP 与 CDP 作为 Claude Code、Codex、Cursor、Playwright、browser-use 的隔离 Chromium 后端。提供 macOS/Windows/Linux 桌面安装包，亦可从源码安装；内置 63 工具 MCP 服务与 moltskin-browser CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 10 个正交 C++ 补丁的 Chromium 159 内核
- 每配置文件独立指纹、cookies 与代理的物理隔离
- 内置 63 工具的零 Runtime.enable MCP 与 moltskin-browser CLI
- 支持从 AdsPower/BitBrowser/Excel/CSV/JSON 批量导入迁移

## 适用场景

- 授权范围内的多区域品牌/店铺账号管理
- 为 Claude Code 等 coding agent 提供带独立指纹与代理的浏览器后端
- 本地化 QA 与隐私隔离场景
- 用 Playwright/browser-use 做带指纹伪装的浏览器自动化

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: **Moltskin** is an open-source **anti-detect fingerprint browser** built on 10 orthogonal C++ patches for Chromium 
> L60: ## MCP & CDP for AI Agents & Developers
> L93: Desktop builds ship with Chromium `159.0.8154.59` bundled out of the box across **macOS Apple Silicon (`arm64`)**, 

## 星数曲线

```mermaid
xychart-beta
    title "yushui2022/Moltskin-Browser 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 266
    line [20, 21, 22, 23, 24, 37, 50, 62, 64, 77, 79, 86, 100, 226, 244]
```

2026-12-04 20 → 2026-12-21 244（+224）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `b0a85d0414d4` · [字段定义](../../DATASET.md)*
