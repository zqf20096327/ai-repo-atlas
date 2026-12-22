# kk8o/wuxian-workshop

⭐ 31 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/kk8o/wuxian-workshop) · [官网](https://wuxianwow.com/workshop) · 个人维护 · 中文 README

**让 AI Agent 自动编写与调试魔兽世界插件的 Windows 工具**

无限工坊是 Windows 上的本机程序（HTTP + MCP 服务，仅监听 127.0.0.1），让支持 MCP 的 AI Agent 为《魔兽世界：无限》客户端编写和调试插件：代码检查（Lua 5.1 语法、API 名、受限函数）、热加载、在运行中的游戏里执行 Lua、读取报错栈/print 输出/截图、查询该客户端的 API 手册。与游戏通信走帧码与字体文件通道，不读内存、不注入代码、不模拟按键。代码 MIT 许可，API 手册数据版权归暴雪娱乐。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 协议接入 Claude Code、Codex、Cursor 等 Agent
- 写完先检查再在运行中的游戏里试错，读取报错栈、print 输出与截图
- 游戏与 App 间用画面帧码和字体文件通信，无内存读取/注入/模拟按键
- 扩展机制：Agent 可将想法做成游戏内/本机/混合的扩展，玩家批准后运行

## 适用场景

- 让 AI Agent 从零写一个魔兽插件并自动调试
- 修改别人写的已安装插件
- 把游戏里做不到的本机能力（声音、文件、本地模型）做成扩展

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **用 AI 写魔兽插件。**
> L5: 无限工坊让你的 AI Agent（Claude Code、Codex、Cursor、Trae、WorkBuddy 等支持 MCP 的 Agent）自己写《魔兽世界：无限》插件、自己调试：从零写一个
> L10: - Windows 10 / 11（64 位）程序，免费，在你自己的电脑上运行。
> L18: |无限工坊 App|`src/wuxianworkshop/`|本机服务（HTTP + MCP，只监听 127.0.0.1）、桌面窗口与托盘、命令行 `wuxian`、安装与自检|

## 星数曲线

```mermaid
xychart-beta
    title "kk8o/wuxian-workshop 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-09", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 24 --> 32
    line [25, 26, 27, 28, 29, 30, 31, 31]
```

2026-11-23 25 → 2026-12-22 31（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4ef769991c1a` · [字段定义](../../DATASET.md)*
