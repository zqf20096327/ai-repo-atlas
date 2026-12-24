# dogancanyucel/steinra

⭐ 5 · Swift · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/dogancanyucel/steinra) · [官网](https://stonefoldstudio.com) · 个人维护

**macOS/Windows 菜单栏资源管理器：让 AI 代理重任务排队不卡机**

以 Swift 编写的菜单栏（macOS）与顶栏（Windows 11）系统监视与任务调度工具：显示内存、CPU、温度与磁盘状态，通过门槛机制（`steinra run` 或 MCP 服务器）让 AI 代理与本地渲染任务按内存/GPU 余量排队、超压时降载。提供任务暂停/恢复、内存释放、磁盘清理、健康检查、历史报告等系统维护功能。自身代码不发起网络连接，GPL-3.0 开源，需 macOS 15+（Apple Silicon）或 64 位 Windows 11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器提供 gpu_status/run_job/job_status/cancel_job 四个工具
- 代理提交重任务按内存/GPU 余量排队，内存压力大时降载
- 支持定时任务（--at，最长 7 天前）与 Gamer mode 一键挂起任务
- 自身代码零网络连接，无账户、无遥测

## 适用场景

- 让 Claude Code/Cursor 等代理的重任务排队执行避免死机
- 本地跑渲染或大模型时监控内存与 GPU 压力
- 清理缓存、释放内存等日常系统维护

## 场景标签

 · 领域:系统工具/资源管理

## 证据(README 行号)

> L63: - **The gate:** agents queue heavy jobs with `steinra run` or the MCP server (below).
> L116: `steinra mcp` is an MCP server (stdio) with four tools: `gpu_status`, `run_job`, `job_status` and `cancel_job`. It

## 星数曲线

```mermaid
xychart-beta
    title "dogancanyucel/steinra 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-21", "2026-12-24"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-10 4 → 2026-12-24 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `a9b1383cf62b` · [字段定义](../../DATASET.md)*
