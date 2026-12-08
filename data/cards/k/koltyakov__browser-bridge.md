# koltyakov/browser-bridge

⭐ 32 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/koltyakov/browser-bridge) · 个人维护

**连接 AI 编码 Agent 与真实 Chrome 标签页的本地桥接工具**

由 Chrome 扩展、原生 CLI 和 MCP 服务组成的本地桥接层：让编码 Agent 以结构化方式读取已打开标签页的 DOM、样式、布局、控制台、网络与无障碍数据，并执行输入、对话框处理和可回滚页面补丁。与从空白上下文启动的无头自动化不同，它保留登录会话、存储与 SPA 状态。通过 Chrome Web Store 或解包安装扩展，CLI 提供平台安装脚本或 npm 引导，支持二十多种主流编码 Agent 的托管配置，覆盖 macOS/Linux/Windows。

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

- 结构化读取 DOM、样式、布局、console 与网络状态，不依赖截图
- 实时页面补丁与按文档回滚历史，验证修复后再落回源码
- MCP 模式自包含，支持旧版与现代无状态 MCP 客户端
- 范围限定于显式启用的单个浏览器窗口，无全局浏览器访问

## 适用场景

- 调试 localhost UI 时让 Agent 读取真实页面状态而非截图
- 验证代码改动在 Chrome 中实际渲染结果
- 在已登录会话和已播种存储的页面中原地测试补丁
- 从任意本地 Agent 或 IDE 运行结构化浏览器检查

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: A local bridge between your coding agent and a real Chrome tab. Browser Bridge gives the agent structured access to 
> L15: Managed installs support Codex (OpenAI), Claude Code, OpenCode, GitHub Copilot, Cursor, Devin Desktop (formerly Win

## 星数曲线

```mermaid
xychart-beta
    title "koltyakov/browser-bridge 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-28", "2026-12-08"]
    y-axis "stars" 28 --> 33
    line [29, 31, 32, 32]
```

2026-11-08 29 → 2026-12-08 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2ee1c8a053db` · [字段定义](../../DATASET.md)*
