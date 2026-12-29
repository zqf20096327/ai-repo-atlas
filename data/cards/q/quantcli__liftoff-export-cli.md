# quantcli/liftoff-export-cli

⭐ 15 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/quantcli/liftoff-export-cli) · 个人维护

**从 Liftoff 健身应用导出并分析训练数据的命令行工具**

Go 编写的命令行工具，用于备份和查看 Liftoff 健身应用中的训练数据：训练记录以 fitdown/JSON/CSV 三种格式导出，支持按动作名（词前缀匹配）与相对/绝对日期过滤，提供每动作 PR 追踪、容量汇总与月度图表，体重数据附带趋势分析与 ASCII 图表。支持 Homebrew 安装与 macOS/Linux/Windows 预编译二进制；认证支持密码登录、代理抓取 refreshToken 导入、CI 环境变量三种方式。README 大篇幅说明磅为规范单位及 exerciseTypes 字段语义，提醒下游 JSON/CSV 消费者避免单位误读。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- fitdown/JSON/CSV 三种导出格式，JSON 可直接管道给 jq 或脚本
- 按 exerciseTypes 分派的统计逻辑，容量与距离不混算
- 体重趋势分析含 ASCII 图表、平台期检测与变化率
- 支持 macOS (Intel+Apple Silicon)/Linux/Windows 预编译二进制

## 适用场景

- 备份我在 Liftoff 里的全部训练记录和体重数据
- 查看某个动作的 PR 进展和月度容量变化
- 把训练数据导出成 CSV 在表格或 pandas 里继续分析
- 给我自己的 agent/脚本提供结构化的训练数据源

## 场景标签

 · 领域:健身/健康数据管理

## 证据(README 行号)

> L3: Export and analyze your workout data from the Liftoff fitness app. A command-line tool to back up gym sessions, trac
> L177: directly — in a script, a notebook, or an LLM agent — read this before you

## 星数曲线

```mermaid
xychart-beta
    title "quantcli/liftoff-export-cli 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-29"]
    y-axis "stars" 11 --> 16
    line [12, 14, 15, 15]
```

2026-11-30 12 → 2026-12-29 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `8ac4156d9a58` · [字段定义](../../DATASET.md)*
