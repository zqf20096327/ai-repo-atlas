# nickisanders/honeycade

⭐ 6 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nickisanders/honeycade) · [官网](https://www.npmjs.com/package/honeycade) · 个人维护

**为 Web 应用布置诱饵游戏与假记录，捕获并封禁 AI 攻击 agent**

以 npm 包形式提供的蜜罐库：在应用中植入隐藏游戏、假记录、诱饵工具与带标记 URL 的注入指令，当访问者触碰时按四级严重度（Notice/High/Critical）触发告警与自动封禁，封禁默认一小时后自动解除。提供 Hono/Express 中间件适配、trustProxy 真实客户端 IP 识别、可插拔状态存储（内存/文件/自实现 Redis 等）与 ECS 格式 SIEM 告警输出。README 说明其定位为早期检测层，不替代常规安全修补。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四级分级响应：从仅记录到按实例完全锁定，可自动或从仪表盘解除
- 针对盲目跟随指令的 agent 的随机化注入诱饵（路径与措辞按实例随机）
- Hono/Express 中间件与 SIEM NDJSON（ECS 格式）告警输出
- 状态可持久化到文件或经 TrapStore 接口接入 Redis/Postgres/Supabase

## 适用场景

- 给 Web 应用加一层针对 AI agent 入侵的早期告警与自动封禁
- 把安全事件以 ECS NDJSON 送入 Elastic/Splunk/Datadog 分析
- 多实例集群共享封禁状态与相同的诱饵种子

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: Recent research found that AI agents sent to break into a system get distracted by games
> L22: |What happens|Alert|Response|

## 星数曲线

```mermaid
xychart-beta
    title "nickisanders/honeycade 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-28 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `25ad6e845362` · [字段定义](../../DATASET.md)*
