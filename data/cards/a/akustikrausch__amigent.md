# akustikrausch/amigent

⭐ 24 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/akustikrausch/amigent) · 个人维护

**MCP 服务器+远程桌面：让 AI 代理或人工远程操控真实 Amiga**

由 PC 端 Python 程序（pipx 安装）与 Amiga 端 amigentd 守护进程组成的双端工具：远程桌面部分将 Amiga 屏幕实时呈现于窗口，支持键鼠、文件拖放、剪贴板与多机列表；MCP 服务器部分（amigent-server）向 Claude Code、Codex 等 MCP 客户端提供工具，代理可运行命令、装软件、拷贝文件并点击程序，安装变更可撤销，AMIGENT_READ_ONLY=1 提供只读工具集。针对慢速 Amiga 与慢网络优化：仅传输屏幕变化区域。需 AmigaOS 2.04+ 与 PC 端 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- amigent-server 以 MCP 服务器形式向任意 MCP 客户端提供 Amiga 控制工具
- 远程桌面仅发送屏幕变化区域，68000/7MHz 下未变化屏幕 80-95ms 刷新
- 代理安装软件可记录变更并撤销，支持只读模式 AMIGENT_READ_ONLY=1
- 磁盘备份输出 WinUAE 可打开的镜像，增量备份且不写入 Amiga 磁盘

## 适用场景

- 用自然语言让 AI 代理在真实 Amiga 上安装软件、跑程序、看调试输出
- 在 PC 窗口里远程操作家里的 Amiga 并传文件
- Amiga 崩溃后让代理读取最近运行记录并解释 guru 报错
- 在 Amiga 上开发程序，代理协助构建与查找内存泄漏

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L34: copies files and clicks through programs. Amigent is an MCP server, so any AI app
> L13:  on your computer, like TeamViewer or VNC.

## 星数曲线

```mermaid
xychart-beta
    title "akustikrausch/amigent 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-12-02 23 → 2027-01-01 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e8606890febc` · [字段定义](../../DATASET.md)*
