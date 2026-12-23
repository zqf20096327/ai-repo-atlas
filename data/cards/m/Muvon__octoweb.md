# Muvon/octoweb

⭐ 138 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Muvon/octoweb) · [官网](https://octoweb.xyz) · 个人维护

**macOS 键盘优先 AI 浏览器：内置侧栏助手并经 MCP 驱动**

基于 WebKit 与 Rust 的 macOS 浏览器，不使用 Electron/Chrome。核心交互为键盘：命令面板模糊搜索标签与历史、10 个快速访问槽、隔离工作区、私有标签。AI 部分依赖本地 octomind agent 服务器：侧栏对话、选中文本解释与改写、后台浏览学习（默认关闭）；浏览器内运行 MCP 服务器（localhost:3434）暴露数十个工具供 Claude Desktop 等 MCP 客户端控制浏览器。另含邮件/日历/笔记/任务/终端面板与 Chrome 扩展支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 键盘优先导航：每个操作有快捷键，命令面板模糊搜索标签与历史
- 内置 AI 侧栏助手与选中文本 AI 改写，经本地 octomind 服务器运行
- 内嵌 MCP 服务器暴露 47 个工具，供外部 AI 客户端控制浏览器
- 隔离工作区、私有标签、历史导入与内置广告拦截

## 适用场景

- 全程键盘操作完成浏览、标签与历史检索
- 在侧栏向 AI 询问当前页面内容并改写选中文本
- 让 Claude Desktop 等 MCP 客户端代为导航和操作网页
- 用工作区隔离不同场景的 Cookie 与浏览数据

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L9: Built on WebKit and Rust. No Electron. No Chrome. No mouse required.
> L23: 2. **AI assistant built in** — Not an extension, not a tab. A sidebar overlay powered by a local octomind agent ser
> L25: 3. **MCP server inside the browser** — Your AI tools can actually *drive* the browser. Octoweb runs an MCP server o

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octoweb 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23"]
    y-axis "stars" 136 --> 150
    line [140, 138, 139, 138, 139, 137, 149, 148, 145, 144, 140, 139, 138, 138]
```

2026-11-24 140 → 2026-12-23 138（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `72c95dd91516` · [字段定义](../../DATASET.md)*
