# siropkin/chrome-bridge

⭐ 15 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/siropkin/chrome-bridge) · [官网](https://chromewebstore.google.com/detail/chrome-bridge/kmhjlnokjigmnimgjjmiahlinjbcebkg) · 个人维护

**让能执行 shell 命令的 AI agent 操作用户现有 Chrome 标签页的 CLI 桥**

由 Chrome 扩展与本地 Node CLI/服务器组成的桥接工具：shell 型 agent（Claude Code、Cursor 或自有脚本）通过命令打开标签页、读取与操作已登录页面，每个步骤以标签页上的紫色提示条可视化展示，用户一键即可收回标签页。本地连接不向开发者发送数据，但 agent 读取的页面内容会发送给其模型提供方。零第三方运行时依赖，MIT 许可，提供 Chrome Web Store 与源码两种安装方式。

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

- 一个扩展加本地 Node CLI，适配任意可运行 shell 命令的 agent
- 工作在用户现有 Chrome 的已登录标签页，无需第二浏览器或调试端口
- 标签页上逐动作可视化提示，一键收回控制权
- 支持按名称区分多个 Chrome profile

## 适用场景

- 让编码 agent 在已登录的内部系统页面里排查保存失败问题
- 在 Bedrock/Vertex/API key 等 Claude 自带浏览器集成不可用的环境下操作浏览器
- 让 agent 在多个 Chrome profile 中按名称定位目标标签页

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: **Your AI agent works in the Chrome you already use.** Open tabs, logged-in accounts, SSO. No second browser, no deb
> L11: - **One extension and a local Node CLI** for any agent that can run a shell command, on any model: Claude Code, ano
> L88: - **Your agent runs shell commands**, whatever model is behind it. That includes Claude Code on Bedrock, Vertex, Fo

## 星数曲线

```mermaid
xychart-beta
    title "siropkin/chrome-bridge 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-06", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-04 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `81f431f9f51b` · [字段定义](../../DATASET.md)*
