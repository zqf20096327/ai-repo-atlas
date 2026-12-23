# zanex-dev/jizaihou

⭐ 5 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/zanex-dev/jizaihou) · 个人维护 · 中文 README

**让 AI 以原生接口控制与监控本地桌面应用的零依赖桥接工具**

零第三方依赖的桌面自动化桥接工具，供 AI 代理操作与监控本地应用和浏览器。控制路径分四层：优先软件钩子、浏览器调试端口（CDP）与 Windows UIA 原生控件，闭源应用才回退到小尺寸 PNG 补丁图像匹配。内置 SQLite WAL 信号内核以 0 LLM token 稳态监控本地长任务，仅在阻塞/停滞时升级为 ≤512 字节的摘要。全部本地运行，仅 stdio/回环地址通信，带防篡改审计链与人机接管机制。要求 Python 3.15+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四层控制路径：JRP/1.1 与 .CT → CDP/COM → 纯 ctypes UIA → 小补丁 ROI 图像匹配
- 0-token 本地信号微内核监控长任务，异常时升级 <500 token 摘要
- 100% Python 标准库实现，零 pip 供应链面，仅回环/stdio 通信
- CaMeL 污点门、SHA-256 审计链与人工移动鼠标即让出控制

## 适用场景

- 跨厂商 CLI 编码代理的窗口间审批与交接流水线
- 0 token 监控本地推理、渲染或构建任务并在阻塞时上报
- 为闭源桌面应用提供原生控件优先的自动化操作
- 对开源软件做 Cheat-Engine 式内存差分扫描并共享 .jct.json 表

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  A zero-dependency automation tool that lets AI control and monitor local desktop apps and browsers through native i
> L28: 1. **100% Zero Third-Party Runtime Dependencies (`dependencies = []`)**: The 6-slot microkernel, SQLite WAL hub, `J
> L56: 1. **Why click pixels when software has a backend?** Traditional GUI Computer-Use agents burn thousands of multimod

## 星数曲线

```mermaid
xychart-beta
    title "zanex-dev/jizaihou 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-23"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-19 5 → 2026-12-23 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b2137a4f4fb8` · [字段定义](../../DATASET.md)*
