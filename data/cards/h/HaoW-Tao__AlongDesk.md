# HaoW-Tao/AlongDesk

⭐ 89 · C# · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/HaoW-Tao/AlongDesk) · 个人维护 · 中文 README

**给 AI Agent 用的 Windows 第二桌面：后台会话独立运行自动化**

在 Windows 会话层创建第二个桌面会话，AI Agent 与自动化工具在后台会话操作应用，不打扰主会话的输入与前台焦点。默认走 RDP 子会话路线，另提供基于实验性 API 的原生无头会话路线；通过 WGC/DXGI 实现跨会话 GPU 纹理共享预览，支持每会话独立音频混音与会话录制。内置后台自动化运行时，发行版附带 MCP server、CLI、agent skill 及 Python/C# 客户端；需管理员权限运行，支持 Windows 10/11 x64 并随附 .NET 10 Desktop Runtime。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 PC 上创建独立 Windows 会话，输入与前台焦点互不干扰
- 跨会话 D3D11 GPU 传输预览（WGC/DXGI 多模式，最高 8K 自定义分辨率）
- 内置 MCP server、CLI、agent skill 与 Python/C# 客户端的后台自动化运行时
- WinPcmFork 跨会话音频路由与同步视频+输入事件录制（需本机安装 FFmpeg）

## 适用场景

- 让 AI Agent 在后台桌面执行桌面自动化任务，同时继续使用主桌面
- 通过 MCP 将 Computer Use 能力接入自己的 Agent 工作流
- 为计算机视觉应用提供最高 120 FPS 的共享内存窗口帧流
- 后台会话内录制应用画面与键鼠事件以便回放核查

## 场景标签

`GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L89: AlongDesk includes a background automation runtime for AI agents and desktop automation tools. The release ships wi
> L30: AlongDesk supports standard RDP child sessions and experimental Full headless interactive sessions. Both routes sha
> L102: AlongDesk supports Windows 10 and 11 x64. The release includes the .NET 10 Desktop Runtime.

## 星数曲线

```mermaid
xychart-beta
    title "HaoW-Tao/AlongDesk 星数(近 5 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 94
    line [10, 36, 84, 87, 87]
```

2026-12-27 10 → 2027-01-02 87（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `acb5db420491` · [字段定义](../../DATASET.md)*
