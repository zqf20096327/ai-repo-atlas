# bitbytelabio/vexdom

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/bitbytelabio/vexdom) · [官网](https://github.com/bitbytelabio/vexdom/tree/main/docs) · 组织维护

**让 agent 驱动真实登录态浏览器的本地桥接工具**

vexdom 提供一个 Rust 单二进制，充当浏览器扩展的 Bridge、命令行与 MCP 服务器；浏览器扩展接管用户已登录的真实标签页并承载侧边栏面板。页面快照为 agent 设计（紧凑、带 ref 地址、增量更新）以减少 token 消耗。所有组件绑定 127.0.0.1，无账号、无云端、无遥测。支持通过侧边栏运行 Claude Code、经 CLI 执行 snapshot/click/read，或由任意 MCP 客户端经 stdio 接入；支持 macOS Homebrew、安装脚本与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制同时提供 Bridge、CLI 与 MCP 服务器
- 面向 agent 的紧凑 ref 寻址增量页面快照
- 驱动真实登录态浏览器，全程本地绑定 127.0.0.1，无账号无遥测
- 兼容 Chrome/Edge/Brave/Arc/Vivaldi/Opera/Chromium 与 Firefox 140+

## 适用场景

- 让 Claude Code 或 MCP 客户端代我操作已登录的网页
- 通过 CLI 读取页面快照并按 ref 执行点击等动作
- 在本地离线环境下做浏览器自动化任务

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: One Rust binary, `vexdom`, is the Bridge the browser extension connects to, the command line and
> L10: an MCP server. The extension acts on your tabs and hosts the side panel. Everything binds to
> L16:     mcp(["Any MCP client"]) -- stdio --> mcpcmd["vexdom mcp"]

## 星数曲线

```mermaid
xychart-beta
    title "bitbytelabio/vexdom 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `b3d34b76b4e2` · [字段定义](../../DATASET.md)*
