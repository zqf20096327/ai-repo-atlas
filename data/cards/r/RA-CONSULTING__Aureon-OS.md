# RA-CONSULTING/Aureon-OS

⭐ 40 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/RA-CONSULTING/Aureon-OS) · [官网](https://aureonzorzatechnologies.pl) · 组织维护

**面向证据密集型工作的自主 AI 操作层，含交易研究**

Aureon OS（Harmonic Nexus Core）是一个 Python 3.11+ 与 Node.js 20 的本地栈，包含 operator API、公共 MCP 服务器、前端仪表盘与 HNC/Auris/QGITA 内进程报告，定位为证据密集、高控制度工作的 AI 操作层，覆盖交易研究、自主操作与研究场景。默认 guarded 模式关闭实盘交易与外部 LLM（离线适配器），发布边界与 go-live 状态标记为 HOLD，提供 require-pin 提交哈希校验机制。源码经 install.sh/install.cmd 安装，Windows 路径声明尚未经实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 operator API、MCP 服务器与仪表盘的本地栈一键 smoke 脚本（Linux/Windows）
- guarded 模式默认禁用实盘交易、真实订单与外部模型 HTTP
- require-pin 机制按固定提交哈希校验源码后才允许启动
- 发布边界与 go-live 状态持续标记 HOLD，并声明无交易 track record

## 适用场景

- 在离线 guarded 模式下本地运行并评估该 AI 操作栈
- 通过公共 MCP 服务器的只读阶段（1-2 阶段）接入
- 在未设置交易所密钥的条件下做只读行情获取与测试

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: **The operating system for evidence-heavy, high-control work: a grounded AI operating layer.**
> L8: Trading research · autonomous operator · planetary/HNC research · a coding organism — one auditable system.
> L41: The smoke sets `AUREON_AUTONOMY_MODE=guarded`, `AUREON_LIVE_TRADING=0`, `AUREON_DISABLE_REAL_ORDERS=1`, `AUREON_DIS

## 星数曲线

```mermaid
xychart-beta
    title "RA-CONSULTING/Aureon-OS 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-19"]
    y-axis "stars" 36 --> 41
    line [37, 38, 39, 40, 40]
```

2026-11-20 37 → 2026-12-19 40（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `d33e4736c321` · [字段定义](../../DATASET.md)*
