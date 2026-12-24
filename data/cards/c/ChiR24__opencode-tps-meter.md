# ChiR24/opencode-tps-meter

⭐ 42 · TypeScript · 推送 2026-12-23 · [GitHub](https://github.com/ChiR24/opencode-tps-meter) · 个人维护

**OpenCode 的实时 token 吞吐率插件，终端内测速**

面向 OpenCode 用户的插件，在终端与 OpenCode Desktop 中实时显示模型输出的 tokens-per-second，附带平均值、token 总数、prompt 缓存命中率与按速度着色。流式阶段按启发式估算 token，步骤结束后以 provider 上报的真实计数替换。支持子代理并行速度统计、模型速度仪表盘、/tps 命令系列与配置文件/环境变量分层设置。Desktop 支持标注为实验性，插件 API 变动可能导致该部分失效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时 TPS、平均值、token 总数与缓存命中率显示
- 子代理逐一速度与并行总量统计
- /tps 系列命令控制仪表盘与显示模式
- 流式估算 + 按模型用 provider 真实计数校正

## 适用场景

- 观察 OpenCode 会话中模型输出的实时生成速度
- 查看各模型的缓存命中情况与 token 开销
- 排查流式输出卡顿是工具运行还是模型变慢

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L17: A live tokens-per-second meter for OpenCode, in the terminal and in OpenCode Desktop.
> L143: - **Tokens are estimated while streaming**, and the estimate is corrected per model against what the provider repo

## 星数曲线

```mermaid
xychart-beta
    title "ChiR24/opencode-tps-meter 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-10", "2026-12-24"]
    y-axis "stars" 38 --> 43
    line [39, 40, 42, 42]
```

2026-11-25 39 → 2026-12-24 42（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b87110906cb5` · [字段定义](../../DATASET.md)*
