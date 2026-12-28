# Yawanaika/agy-market

⭐ 5 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/Yawanaika/agy-market) · [官网](https://yawanaika.github.io/agy-market/) · 个人维护 · 中文 README

**Google Antigravity 的社区插件可视化市场与管理器**

以 Google Antigravity 原生插件形式运行，组合 MCP Server、SEP-1865 MCP App 可视化控制台与双语静态 Web Storefront。核心机制包括：每日 GitHub/npm 自动发现社区插件、双语智能搜索、安装前静态能力扫描（shell/network/fs 等红线披露）、默认 --ignore-scripts 与原子回滚的安全安装、本地快照与 WebDAV/Gist 云同步，以及重复命名、MCP 冲突等诊断。通过 npm/npx 或 GitHub Release 分发，需 Node.js 运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日自动 GitHub/npm 插件发现与双语智能搜索（find_plugin）
- 安装前静态能力扫描与红线警告，默认 --ignore-scripts 加原子回滚
- 本地快照（0600）、JSON 导入导出与 HTTPS WebDAV/Gist 云同步
- 内置诊断：插件名冲突、MCP 冲突、缺失 PATH 二进制等检测

## 适用场景

- 发现并安装社区 Antigravity/MCP 插件
- 多台机器间同步插件配置与备份
- 安装前审查插件的权限与安全能力

## 场景标签

 · 领域:开发者工具/插件生态管理

## 证据(README 行号)

> L18: **AGY Market** is a native Google Antigravity (AGY) plugin combining an **MCP Server**, an interactive **SEP-1865 M
> L31: - **Multi-Source Discovery & Daily GitHub Sync**: Combines the built-in curated catalog, daily automated GitHub-syn
> L37: - **Safe Install / Update / Uninstall & Live Operations Queue**: Supports catalog entries, npm packages, GitHub rep

## 星数曲线

```mermaid
xychart-beta
    title "Yawanaika/agy-market 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-23", "2026-12-28"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-16 3 → 2026-12-28 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `83a09e0d11d4` · [字段定义](../../DATASET.md)*
