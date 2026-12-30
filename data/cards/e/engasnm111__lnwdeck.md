# engasnm111/lnwdeck

⭐ 13 · Rust · MIT · 推送 2026-11-23 · [GitHub](https://github.com/engasnm111/lnwdeck) · 个人维护 · 中文 README

**Windows 本地 AI 用量与配额追踪桌面应用**

面向 Windows 用户的本地 AI 用量统计工具：读取本机 AI 工具已写入的本地数据文件，记录请求、输入/输出 token、模型与时间戳，从内置本地价格目录计算费用，并展示各提供商上报的剩余配额；缺失配额时只显示用量数据，不生成百分比。提供预算、告警、诊断与脱敏 JSON 导出，附带悬浮配额小部件与桌面宠物。全程本地运行，无需账号、服务器或云同步，MIT 许可。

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

- 读取本地 AI 工具已写入的数据文件，扫描为只读且有界
- 提供商上报配额与用量历史分离，缺失时不虚构百分比
- 内置本地价格目录计算费用，无精确匹配时给出估算
- 预算、告警、脱敏 JSON 导出与悬浮小部件/桌面宠物

## 适用场景

- 集中查看本机多个 AI 编码工具的 token 消耗与费用
- 监控各订阅套餐的剩余配额，避免超限
- 对 AI 用量数据做本地导出与预算告警

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Universal AI usage and quota tracker for Windows. lnwdeck reads the local
> L5: shows provider-reported quota. It is local-only: no account, server or cloud
> L163: The Overview page is a local TokenTracker-style analytics dashboard. It combines

## 星数曲线

```mermaid
xychart-beta
    title "engasnm111/lnwdeck 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-30 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `99307c504161` · [字段定义](../../DATASET.md)*
