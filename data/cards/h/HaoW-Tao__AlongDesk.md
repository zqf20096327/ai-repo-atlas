# HaoW-Tao/AlongDesk

⭐ 36 · C# · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/HaoW-Tao/AlongDesk) · 个人维护 · 中文 README

**给 Windows 加第二会话桌面，让 AI 与自动化后台操作应用**

在 Windows 会话层创建同用户的第二个交互桌面，AI agent 与自动化工具在后台会话操作应用，主会话输入与前台焦点不受干扰。支持 RDP 子会话（默认）与实验性原生无头会话两条路线；通过 WGC/DXGI 捕获 GPU 纹理做跨会话预览，避免 CPU 回读与编解码；内置 WinPcmFork 引擎做跨会话音频分流与独立音量。发布包含 MCP server、CLI、agent skill 与 Python/C# 客户端，提供 UI 结构化观察、16 步复合动作与执行回执。仅支持 Windows 10/11 x64，以管理员身份运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同机第二交互会话：独立光标、按键状态与前台焦点，后台自动化不干扰主会话输入
- 跨会话 GPU 纹理传输（WGC/DXGI），支持至 8K 分辨率与自定义刷新率
- 内置计算机使用运行时：MCP server、CLI、agent skill、Python/C# 客户端
- 复合动作单请求最多 16 步，执行回供 agent 超时/断连后核查

## 适用场景

- 让 AI agent 在后台桌面操作软件，同时我在主桌面正常工作
- 批量桌面自动化任务不被输入法快捷键拦截
- 在主显示器上以高刷新率预览后台会话画面

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: AlongDesk creates a separate Windows session on the same PC under your current user account. AI agents and automati
> L83: AlongDesk includes a background automation runtime for AI agents and desktop automation tools. The release ships wi
> L96: AlongDesk supports Windows 10 and 11 x64. The release includes the .NET 10 Desktop Runtime, and the host runs as ad

## 星数曲线

```mermaid
xychart-beta
    title "HaoW-Tao/AlongDesk 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-28"]
    y-axis "stars" 8 --> 38
    line [10, 36]
```

2026-12-27 10 → 2026-12-28 36（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `76cbe49f8f31` · [字段定义](../../DATASET.md)*
