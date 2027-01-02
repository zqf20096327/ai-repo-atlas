# YourTraceApps/trace-engine

⭐ 13 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/YourTraceApps/trace-engine) · [官网](https://www.yourtraceapp.com/engine/) · 个人维护

**把多台自有电脑连成一体，跨机运行应用与本地 AI 模型**

跨 macOS/Windows/Linux 的自托管分布式计算工具：将用户拥有的多台电脑连接后，把处理器、内存、显卡与存储合并使用。提供 Computers（连接与策略设置）、Apps（跨机运行应用窗口）、Storage（远程文件夹如本地驱动器）、AI Models（跨机调用与最多四机拆分大模型）、Activity（用量统计）页面；支持数千文件的任务分发、应用经配对码接入，并通过 Ollama 在本地运行模型。提供各平台安装包与开发者工具包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 跨 Mac/Windows/Linux 合并内存、处理器、显卡与存储
- AI 模型可在任意一台电脑调用，大模型可拆分至最多四台
- 应用窗口本地打开、计算在远端执行的跨机应用运行
- 任务分发：数千文件由空闲电脑分摊处理，支持 WebAssembly 程序

## 适用场景

- 让笔记本借用闲置的 Mac mini/家庭服务器的内存与算力
- 在局域网内跨机运行本地 LLM 并保持隐私
- 把大文件存到其他电脑的磁盘上像本地驱动器一样访问
- 将批量处理任务分摊给家中所有空闲电脑

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Connect the computers you own, and use them as one.**
> L35: **AI Models** Use a model on any of your computers as if it were on this one. A model too big for one can be split 
> L105: AI models run through Ollama, which has its own local port

## 星数曲线

```mermaid
xychart-beta
    title "YourTraceApps/trace-engine 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 14
    line [7, 13, 13]
```

2026-12-31 7 → 2027-01-02 13（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e63ccd5d58de` · [字段定义](../../DATASET.md)*
