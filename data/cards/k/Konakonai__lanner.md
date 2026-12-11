# Konakonai/lanner

⭐ 6 · Rust · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/Konakonai/lanner) · 个人维护 · 中文 README

**Linux 桌面应用：统计 AI 编码代理的 token 用量与成本**

读取本机上 Claude Code、Codex 等 AI 编码代理留下的会话日志，按天/模型/项目/请求统计 token 去向，并按 API 价格折算费用；同时展示各模型的首 token 延迟与输出速度、会话明细、缓存命中率与订阅限额余量。纯本地读取，默认仅联网拉取公开价格表；支持 Flatpak/Nix/AUR/源码安装，并提供 CLI 输出文本或 JSON。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 5 种编码代理的本地日志并实时更新用量统计
- 按 API 价格折算每次请求费用，含缓存读写计费
- 展示各模型首 token 时间与每秒输出 token 分布
- lanner report/status 命令行输出文本或 JSON

## 适用场景

- 追踪各项目各模型每天消耗的 token 与折算成本
- 查看订阅限额余量及重置时间
- 对比不同模型的速度与费用分布

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L8: Lanner is a GTK 4 and libadwaita app for Linux. It reads the logs that coding agents keep on your
> L9: computer and shows where the tokens go and what they would cost at API prices: by day, by model,
> L52: |Agent|Logs read|Moved by|

## 星数曲线

```mermaid
xychart-beta
    title "Konakonai/lanner 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-02 4 → 2026-12-11 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ec64b457a303` · [字段定义](../../DATASET.md)*
