# trrrrrryg/muse-computeruse

⭐ 66 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/trrrrrryg/muse-computeruse) · 个人维护 · 中文 README

**让 Muse 智能体经 MCP 稳定远程操控 Windows 电脑的桥接套件**

面向 Muse 智能体的 Windows 远程操控套件，由三部分组成：目标 PC 上的 FlaUI-MCP（32 个 windows_* 原子工具）、零第三方依赖的 bridge.py v2.1（注入 7 个复合工具，共 39 个），以及 Muse VM 侧的 Python 客户端。链路为 Tailscale + 自愈 SSH 隧道 → 本机交互会话桥 → MCP。感知默认走 UIA 语义树并本地剪枝，自绘界面切压缩 JPEG 视觉兜底；支持双屏混合 DPI 原位还原、批量动作、防输入法粘贴，并以登录计划任务跨越 Session 0 隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Bridge v2.1 纯 Python 3.12 标准库，透明注入 7 个复合工具，总计 39 个工具
- UIA 语义树 + bridge_find_elements 本地剪枝，自绘界面切 40–65 KB JPEG 视觉兜底
- 双屏混合 DPI 原位还原唤醒，含最小化/托盘窗口防重开
- SSH 隧道按需自愈，回环监听 + 常量时间密钥鉴权 + Tailnet 网段白名单

## 适用场景

- 让 Muse 智能体远程操作我的 Windows 电脑跑日常软件
- 通过 MCP 桥自动化微信收发消息与文件
- 跨双屏、混合 DPI 环境下远程唤醒和操作已运行应用

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L23: > **一句话定位**：专为 **Muse** 打造的本地 Windows 电脑操控套件——让 **Muse** 经由 **Tailscale + 自愈 SSH 隧道 → 本机交互会话桥（`bridge.py v2.1`）→ Fl
> L42: 1. **协议转换与会话托管**：`FlaUI.Mcp.exe` 是纯本地 `stdio`（NDJSON）型 MCP 服务端，没有 HTTP 接口。`bridge.py` 常驻宿主并代办一次 MCP `initialize` 握手
> L56: 原生 `FlaUI-MCP v1.5.0` 提供 32 个 `windows_*` 原子工具。`bridge.py v2.1` **零第三方依赖**（纯 Python 3.12 标准库 + Win32/GDI+ `ctypes`）

## 星数曲线

```mermaid
xychart-beta
    title "trrrrrryg/muse-computeruse 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 46 --> 67
    line [47, 49, 48, 50, 51, 52, 53, 55, 58, 60, 61, 62, 63, 65, 66, 66]
```

2026-12-03 47 → 2027-01-01 66（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `afd6aa45d41b` · [字段定义](../../DATASET.md)*
