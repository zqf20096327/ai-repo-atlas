# lhe-hl/TokenBoxes

⭐ 70 · Rust · 推送 2026-12-31 · [GitHub](https://github.com/lhe-hl/TokenBoxes) · [官网](https://tokenboxes.netlify.app/) · 个人维护 · 中文 README

**Windows 桌面小组件：汇总本地 AI 编程工具的 Token 用量与配额**

基于 Tauri 2 + Rust 的 Windows 便携小组件，读取本机 Claude Code、Codex、Antigravity、Zcode、DeepSeek Harness、WorkBuddy 六种 CLI 的本地日志，统计各模型真实消耗、缓存命中率与按官方单价估算的成本，提供每小时/每日/年度热力图等图表；「用量情况」页可经本机 CLI 查询 Codex 与 Antigravity 实时配额与重置倒计时。纯读本地文件不上传，采用增量账本保留历史，依赖系统自带 Edge WebView2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取六种 AI CLI 工具的本地日志并按模型细分统计
- 将输入拆分为新输入/缓存写入/缓存命中，计算缓存命中率
- 内置 250 个模型价格表用于成本估算
- 实时配额查询带 5 分钟本地缓存与离线快照兜底

## 适用场景

- 查看各 AI 编程工具按模型细分的 Token 消耗与费用估算
- 监控 Codex/Antigravity 订阅配额剩余与重置倒计时
- 审计日志被清理后仍保留历史用量数据

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L10: **一款 Windows 桌面小组件：把本机 AI 编程工具的 Token 用量与实时账户配额，装进一张 5.5 MB 液态玻璃卡片。**
> L12: 它只读取你电脑上已有的本地日志——Claude Code、Codex、Antigravity、Zcode、DeepSeek Harness、WorkBuddy 各家 CLI 干了多少活、烧了多少缓存、花了多少钱，一目了然；切到「用
> L55: - **配额查询（「用量情况」）**：顶栏水滴胶囊切到「用量情况」即可查看 Codex 和 Antigravity 的实时配额与重置倒计时，按需拉取、带 5 分钟本地缓存、离线快照兜底与 API Key 中性识别

## 星数曲线

```mermaid
xychart-beta
    title "lhe-hl/TokenBoxes 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6 --> 75
    line [11, 50, 68, 69, 70, 70]
```

2026-12-26 11 → 2027-01-01 70（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f161c24c8aac` · [字段定义](../../DATASET.md)*
