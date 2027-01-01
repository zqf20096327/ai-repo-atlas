# HaoW-Tao/AlongDesk

⭐ 87 · C# · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/HaoW-Tao/AlongDesk) · 个人维护 · 中文 README

**给开发者/AI agent 提供后台运行的 Windows 第二桌面**

在 Windows 会话层创建同一账户下的第二交互桌面：AI agent 与自动化工具在后台会话操作应用，用户主会话输入与前台焦点不受干扰。支持 RDP 子会话与实验性原生无头会话两种路线，提供跨会话 D3D11 GPU 纹理预览（WGC/DXGI 模式）、按会话音频混音（WinPcmFork），并内置 MCP 服务器、CLI、agent skill 与 Python/C# 客户端供 agent 集成桌面操作。需 Windows 10/11 x64 与管理员权限，Full 路线要求 Windows 11 25H2。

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

- 会话层第二桌面：后台点击/键盘/前台焦点与主会话相互隔离
- 跨会话 GPU 纹理传输，避开 CPU 回读与视频编解码
- 内置 MCP 服务器、CLI、agent skill 及 Python/C# 客户端
- 复合动作单请求最多 16 步，附带执行回执可查

## 适用场景

- 让 AI agent 在后台桌面操作应用而不占用我的鼠标键盘
- 边工作边观察后台自动化任务（PiP/透明覆盖视图）
- 给浏览器等单实例应用在两个会话中隔离运行

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: AlongDesk operates at the Windows session layer. Both sessions share the current user's installed applications, set
> L83: AlongDesk includes a background automation runtime for AI agents and desktop automation tools. The release ships wi
> L96: AlongDesk supports Windows 10 and 11 x64. The release includes the .NET 10 Desktop Runtime, and the host runs as ad

## 星数曲线

```mermaid
xychart-beta
    title "HaoW-Tao/AlongDesk 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 94
    line [10, 36, 84, 87]
```

2026-12-27 10 → 2027-01-01 87（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `dd753b22cdfb` · [字段定义](../../DATASET.md)*
