# koltyakov/browser-bridge

⭐ 33 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/koltyakov/browser-bridge) · 个人维护

**让编码 Agent 访问真实 Chrome 标签页的本地桥接工具**

由 Chrome 扩展、原生 CLI 守护进程与 MCP/CLI 接口组成的本地桥接层：把当前已打开的真实浏览器标签页（含登录态、存储、SPA 状态）以结构化数据暴露给编码 Agent，提供 DOM/样式/布局/控制台/网络/可访问性读取、原生输入与对话框处理、可回滚页面补丁、HAR 导出与录制。按窗口显式授权、本地运行、不依赖云服务。通过 Chrome 商店安装扩展，脚本安装原生 CLI，接入 MCP 客户端使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从真实标签页出发的检查：保留登录态、feature flag、SPA 状态
- 结构化 DOM/样式/布局/网络/可访问性读取，截图为后备
- 可回滚的页面补丁机制与按文档回滚历史
- MCP 模式自包含，支持旧版与 2026-07-28 无状态修订

## 适用场景

- 调试 localhost UI 时让 Agent 读取 DOM、控制台与网络状态
- 在真实页面上打补丁验证修复后再改源码
- 导出脱敏的 metadata-only HAR 1.2 证据
- 从任意本地 Agent 或 IDE 运行结构化浏览器检查

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Browser Bridge (BBX): Connect AI Agent and Browsers
> L7: A local bridge between your coding agent and a real Chrome tab. Browser Bridge gives the agent structured access to 
> L118: MCP mode is self-contained: the dual-era stdio server supports legacy MCP clients and modern stateless MCP revisio

## 星数曲线

```mermaid
xychart-beta
    title "koltyakov/browser-bridge 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-28", "2026-12-16", "2026-12-17"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-18 31 → 2026-12-17 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `28bd9702c214` · [字段定义](../../DATASET.md)*
