# TseringYuu/pi-desktop

⭐ 4 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/TseringYuu/pi-desktop) · [官网](https://pi-desktop.aiware.store) · 个人维护 · 中文 README

**Pi CLI 的原生桌面客户端，带开放桌面扩展 SDK**

用 Rust/Tauri/TypeScript 构建的 Pi CLI 桌面客户端，映射并复用本地 Pi CLI 的全部能力：配置、会话、模型、MCP、Skills、提示模板与键位与终端共享且互不污染。提供 macOS/Windows/Linux 安装包，首次启动自动检测 Pi CLI，缺省时自动安装官方 CLI 与运行时。通过开放的 Desktop SDK，可不经修改应用源码生成并热加载自定义扩展（工作台、皮肤等），支持 ⌘⇧E 切换扩展或进入安全模式。项目声明为非官方社区独立项目，与 Pi 原作者无隶属关系。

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

- 映射并复用 100% 本地 Pi CLI 能力，与终端配置共享且零污染
- macOS 签名公证 .dmg、Windows NSIS/MSI、Linux .deb/.rpm/.AppImage 安装包
- 开放 Desktop SDK：自然语言指令生成扩展并热加载，可切换扩展/安全模式
- 首次启动自动检测并按需自动安装官方 Pi CLI

## 适用场景

- 在桌面环境中使用 Pi CLI 的编码代理会话
- 为特定领域工作流定制专属工作台或界面皮肤
- 终端与桌面双端共享同一套 Pi 配置与会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Pure, lightweight, native desktop client for Pi CLI**
> L12: `pi desktop` maps and reuses 100% of your local Pi CLI capabilities — configuration, sessions, models, MCP, Skills,
> L64: `pi desktop` is an independent, unofficial community open-source project and is not affiliated with Mario Zechner o

## 星数曲线

```mermaid
xychart-beta
    title "TseringYuu/pi-desktop 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-31 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `857a7e112b87` · [字段定义](../../DATASET.md)*
