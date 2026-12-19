# yushui2022/Moltskin-Browser

⭐ 100 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/yushui2022/Moltskin-Browser) · [官网](https://github.com/yushui2022/Moltskin-Browser/releases) · 个人维护 · 中文 README

**面向多账号与 AI Agent 的开源反检测指纹浏览器**

基于对 Chromium 159 施加 10 个 C++ 补丁构建的反检测指纹浏览器，每个配置文件提供独立硬件/Canvas/WebGL/WebRTC 指纹、独立 cookie 与独立代理，内置 11,474 条硬件指纹池与 300+ 系统字体模板。既可作为桌面端多账号浏览器使用，也可作为隔离 Chromium 后端通过 63 工具的 MCP 服务器、moltskin-browser CLI 或 3 行 CDP 接入供 Claude Code、Codex、Cursor、Playwright、browser-use 等调用。提供 macOS/Windows/Linux 桌面安装包与源码安装；项目处于 Beta 阶段，未经第三方安全审计。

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

- 10 个正交 C++ 补丁的 Chromium 159 内核，附指纹检测通过率数据
- 每个 profile 物理隔离：指纹、cookie、代理独立
- 63 工具零 Runtime.enable 的 MCP 服务器与 moltskin-browser CLI
- 双模式 Agent 控制（fast/human）与批量导入（Excel/CSV/JSON/AdsPower/BitBrowser）

## 适用场景

- 多区域品牌/店铺账号的隔离管理
- 为编码 Agent 提供带独立指纹与代理的浏览器后端
- 批量导入既有指纹浏览器配置做迁移
- 本地化 QA 与隐私隔离浏览

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: **Moltskin** is an open-source **anti-detect fingerprint browser** built on 10 orthogonal C++ patches for Chromium 
> L37: |**Dual-Mode AI Control (`auto` · `fast` / `human`)**|`119–152 ms` fast form pipeline on normal pages, automatic Fi
> L60: ## MCP & CDP for AI Agents & Developers

## 星数曲线

```mermaid
xychart-beta
    title "yushui2022/Moltskin-Browser 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 12 --> 108
    line [20, 21, 22, 23, 24, 37, 50, 62, 64, 77, 79, 86, 100]
```

2026-12-04 20 → 2026-12-19 100（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `489729d13b43` · [字段定义](../../DATASET.md)*
