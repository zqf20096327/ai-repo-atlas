# andrew-serrao/bloomgauge

⭐ 27 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/andrew-serrao/bloomgauge) · [官网](https://bloomgauge.io) · 个人维护

**Apple Silicon Mac 上的 Darkbloom 收益仪表盘与模型管理工具**

面向在 Apple Silicon Mac 上运行 Darkbloom 推理并赚取收益的个人提供者的本地仪表盘：从 ~/.darkbloom 状态与 Darkbloom 账户 API 读取已确认收益，轮询公开网络端点展示需求与定价，通过本地遥测读取 CPU/GPU/内存/温度，历史存入 SQLite 并在 127.0.0.1:8765 提供本地 Web 面板；可选通过 Tailscale 在手机查看或控制，模型切换走 Darkbloom 官方 CLI。模型切换默认关闭，应用本身不承诺提升收益；源码公开但日常开发在私有仓库，官方构建来自 bloomgauge.io。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Pulse 实时计费速率表：近 7 天、各模型、近一小时收益
- 网络需求视图：公开流量、容量、定价与需求告警
- Manager 保持所选模型运行并在停滞后恢复，切换规则可开关
- 最多 500 台 Mac 的合并只读视图与菜单栏快捷操作

## 适用场景

- 查看自己在 Darkbloom 上的确认收益与每小时每模型明细
- 根据网络需求决定 Mac 应该服务哪个模型
- 监控提供服务的主机 CPU/GPU/温度健康状态
- 通过手机（Tailscale）远程启动或切换模型

## 场景标签

 · 领域:AI 基础设施/推理提供者工具

## 证据(README 行号)

> L5: Darkbloom pays Mac owners to serve AI inference on idle hardware. What you earn depends heavily on which model your 
> L19: - **Manager**: keeps your chosen model running and recovers it after a stall. Model switching is off by default; tu
> L63: - reads provider state from `~/.darkbloom/daemon-state.json`

## 星数曲线

```mermaid
xychart-beta
    title "andrew-serrao/bloomgauge 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-16", "2026-12-26"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-11-27 25 → 2026-12-26 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `191f73b4f536` · [字段定义](../../DATASET.md)*
