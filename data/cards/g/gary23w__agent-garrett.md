# gary23w/agent-garrett

⭐ 125 · Zig · MIT · 推送 2026-12-20 · [GitHub](https://github.com/gary23w/agent-garrett) · [官网](https://agent.garrettstimpson.ca) · 个人维护

**在本地电脑上运行工具的桌面 AI 代理应用**

单一程序 `garrett` 启动本地服务器与桌面窗口，提供可执行操作的聊天：运行 shell 命令与 Python、读写工作目录文件、抓取网页。聊天、定时任务与多代理 swarm（需 Max 计划）默认使用托管账号推理，消耗配额与积分；另提供本地推理模式（自备本地模型服务器端口与模型名）与单次临时托管模式作为隐私选项。可选浏览器扩展让应用驱动用户自己浏览器的一个后台标签页。支持 Windows/macOS/Linux 及移动端 Web 应用，从源码构建需 Zig 0.16。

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

- 聊天可执行本地工具：shell、Python、文件读写、网页抓取
- 定时任务与多代理协同（swarms，需 Max 计划）
- 本地推理模式可跳过登录与托管回退，仅模型服务器接收对话
- 支持 Microsoft Store/winget/brew/Linux 多仓库/Flatpak/安装脚本等多种分发

## 适用场景

- 让代理在本地电脑上代为执行命令与文件操作
- 给提示词设置计划由应用定时运行
- 多代理围绕同一目标协作
- 使用自有本地模型服务器避免对话上传托管服务

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: The Agent Garrett desktop app runs tools on your computer. Regular chats, scheduled tasks and
> L21: - **Chat.** A chat that can act: it runs shell commands and Python, reads and writes files in its
> L41: - **Desktop chat uses hosted inference.** Requests count against your allowance and credits.

## 星数曲线

```mermaid
xychart-beta
    title "gary23w/agent-garrett 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 118 --> 126
    line [119, 121, 122, 123, 124, 125, 125]
```

2026-12-13 119 → 2026-12-21 125（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `9f61acd3b8ad` · [字段定义](../../DATASET.md)*
