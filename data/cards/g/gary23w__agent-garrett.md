# gary23w/agent-garrett

⭐ 125 · Zig · MIT · 推送 2026-12-22 · [GitHub](https://github.com/gary23w/agent-garrett) · [官网](https://agent.garrettstimpson.ca) · 个人维护

**本地执行工具的桌面 AI 代理应用：聊天、定时任务与多代理协作**

用 Zig 编写的单程序桌面应用：启动本地服务器并叠加桌面窗口。聊天代理可在本机运行 shell 命令与 Python、读写文件、抓取网页，并可选用账户侧工具；支持按计划执行提示的定时任务、多代理协作的 swarms（需 Max 计划）、只读导入网页聊天记录、可选浏览器扩展驱动后台标签页。默认使用托管推理并计入额度，也提供本地推理服务器模式与一次性托管提问模式。覆盖 Windows/macOS/Linux 及移动端 Web 应用，MIT 许可。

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

- 代理在本机运行 shell/Python、读写文件与抓取网页
- 定时任务与多代理 swarms 协作（swarms 需 Max 计划）
- 本地推理模式：接入自建的本地推理服务器并跳过登录
- 可选浏览器扩展以用户登录驱动后台标签页

## 适用场景

- 让聊天代理在本机执行命令、处理文件与网页抓取
- 为提示词设置计划定时自动执行
- 多个代理协同完成同一目标
- 通过本地推理服务器避免对话进入托管服务

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L21: - **Chat.** A chat that can act: it runs shell commands and Python, reads and writes files in its
> L25: - **Tasks.** Give a prompt a schedule and the app runs it for you.
> L26: - **Swarms.** Several agents working one goal together. Swarms need the Max plan, and only

## 星数曲线

```mermaid
xychart-beta
    title "gary23w/agent-garrett 星数(近 8 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 118 --> 127
    line [119, 121, 122, 123, 124, 125, 126, 125]
```

2026-12-13 119 → 2026-12-23 125（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 low · 依据 README sha `bcb8a9c60071` · [字段定义](../../DATASET.md)*
